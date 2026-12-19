# Daily SEO log (business / MSP pages)

## 2026-10-07
- Added `scripts/seo_audit.py` (did not exist): checks title, meta description, canonical-in-sitemap, single h1. Reports 0 errors, 20 length warnings.
- New page `/industries/law-firms` (Service + FAQPage + Breadcrumb JSON-LD), linked from `industries.html`, added to sitemap.
- Target keywords: IT support for law firms BC, managed IT law firm Lower Mainland, Law Society of BC cloud computing IT.
- No invented facts; Law Society/PIPA statements are general and defer to counsel.
- Next steps: fix long titles/descriptions (listed by the audit; services.html description is 204 chars); blog post "IT requirements for a new law firm in BC"; `/industries/medical-clinics` and `/industries/dental` pages; link law-firms page from location pages; owner to verify Law Society wording.

## 2026-10-08
- New blog post `/blog/it-requirements-new-law-firm-bc` (~1,900 words, BlogPosting JSON-LD): setup checklist covering email/MFA, practice-management software, document storage, Law Society cloud due diligence, devices, backup, insurance. No prices or statistics; Law Society/PIPA statements kept general with a defer-to-regulator note.
- Added to `blog/index.html` (list + JSON-LD), `sitemap.xml`, and linked from `/industries/law-firms`.
- Target keywords: IT requirements new law firm BC, law firm IT setup checklist BC, Law Society of BC cloud computing.
- Next steps: `/industries/medical-clinics` and `/industries/dental` pages; "Is Clio secure enough for Law Society of BC rules" post; link law-firms page from location pages; shorten long titles flagged by the audit (blog posts mostly); owner to verify Law Society wording.

## 2026-10-09
- New vertical page `/industries/medical-clinics` (Service + FAQPage + Breadcrumb JSON-LD): EMR environments (OSCAR Pro, Accuro, TELUS PS Suite, Med Access named only as software we support around, not partnerships), PIPA/PIPEDA safeguards, backups, ransomware readiness, e-fax, imaging, front-desk reliability. Regulators described generally with a defer-to-college/counsel note; no prices, stats or clients.
- Linked from `industries.html` clinic section, `industries/law-firms`, and all 10 location pages (short cross-link sentence only; no city-swapped content). Added to `sitemap.xml`.
- Target keywords: IT support medical clinics BC, dental office IT support Lower Mainland, EMR IT support BC, clinic managed IT.
- Next steps: `/industries/dental` page only if it can be distinct (dental imaging, practice software); blog "EMR backup best practices for BC clinics"; "Is Clio secure enough for Law Society of BC rules" post; give location pages genuinely local content; shorten long titles flagged by audit (blog posts, services description 204 chars); owner to confirm college names and which EMRs the team actually supports.

## 2026-10-10
- Audit: 0 errors at start (52 length/lastmod warnings, mostly pre-existing).
- New blog post `/blog/emr-backup-best-practices-bc-clinics` (~1,400 words, BlogPosting + Breadcrumb JSON-LD): hosted vs on-prem EMR, RPO/RTO, 3-2-1 plus isolated copy, what to include, encryption, restore testing, monitoring, recovery runbook, checklist. No prices, stats or clients; regulator references general with defer-to-advisors note. CTA: free IT assessment + phone.
- Added to `blog/index.html` (list + JSON-LD) and `sitemap.xml`; linked from `/industries/medical-clinics`; bumped lastmod for blog index and medical-clinics.
- Target keywords: EMR backup best practices BC, clinic backup ransomware BC, EMR disaster recovery.
- Next steps: "Is Clio secure enough for Law Society of BC rules" post; `/industries/dental` only if distinct; genuinely local content for location pages; stale sitemap lastmods (52 audit warnings); owner to confirm which EMRs/backup tools the team supports (TODO comment in post).

## 2026-10-11
- Audit: 0 errors at start (45 mostly lastmod/length warnings).
- New blog post `/blog/clio-law-society-bc-security` (~1,350 words, BlogPosting + Breadcrumb JSON-LD): vendor-vs-firm security layers, due-diligence questions, configuration baseline (MFA, least privilege, offboarding), trust-accounting safeguards, email/devices, checklist and FAQ. No prices, stats or clients; Law Society/PIPA statements general with defer-to-regulator note; TODO owner comments for linking current Law Society guidance, trust-accounting products and data residency.
- Added to `blog/index.html` (list + JSON-LD) and `sitemap.xml`; linked from `/industries/law-firms`; bumped lastmod for blog index and law-firms.
- Target keywords: is Clio secure BC, Law Society of BC cloud computing, law firm practice management security.
- Next steps: `/industries/dental` only if distinct; genuinely local content for location pages; stale sitemap lastmods; owner to review Law Society wording and TODOs.

## 2026-10-12
- Audit: 0 errors at start (44 mostly lastmod warnings).
- New vertical page `/industries/dental` (Service + FAQPage + Breadcrumb JSON-LD): practice software (Dentrix, Eaglesoft, Open Dental named only as software supported around, not partnerships), digital imaging, backups, privacy, ransomware, new builds. Uses owner-confirmed pricing ($95/user/month, min 5, 1-year, extras billed separately, free on-site if not fixable remotely) and free assessment (within 300 km of Abbotsford or remote). CTA: Book a free IT assessment + phone.
- Linked from `industries.html` and `/industries/medical-clinics` (whose CTA now reads "Book a free IT assessment"); added to `sitemap.xml`; bumped lastmod for industries and medical-clinics.
- Target keywords: IT support dental office BC, dental IT Lower Mainland, managed IT dentist Abbotsford, orthodontist IT support.
- Next steps: `/industries/physiotherapy` (or allied health) and `/industries/veterinary` only if distinct; genuinely local content for location pages; stale sitemap lastmods; owner to confirm dental software experience (TODO in page) and add pricing/CTA facts to law-firms page.

## 2026-10-13
- Audit: 0 errors at start (47 mostly lastmod warnings); 0 errors at end.
- New vertical page `/industries/allied-health` (Service + FAQPage + Breadcrumb JSON-LD) for physiotherapy, chiropractic, massage, naturopathic and counselling/psychology clinics: booking/charting access, confidential notes on devices, shared-space network segmentation, practitioner-owned devices, virtual care setup, backups, ransomware. Owner-confirmed pricing and free assessment facts used; no product names, clients, stats. Owner confirmed (follow-up): supports all major booking/charting products; custom billing for clinics under 5 users.
- Linked from `industries.html`, `/industries/medical-clinics`, `/industries/dental`; added to `sitemap.xml`; bumped lastmod for industries and medical-clinics.
- Target keywords: IT support physiotherapy clinic BC, chiropractor IT support, counselling office IT security, allied health managed IT Lower Mainland.
- Next steps: `/industries/veterinary` only if distinct; add pricing/CTA facts to law-firms page; genuinely local content for location pages; stale lastmods; owner to resolve TODOs.
- Owner request: added "custom billing for fewer than 5 users" (same $95/user/month structure otherwise) to every page that states pricing: services.html (Offer JSON-LD, pricing card, pricing line), free-it-assessment.html (FAQ + JSON-LD), industries/dental, industries/allied-health.

## 2026-10-14
- Audit: 0 errors at start (50 mostly lastmod warnings).
- `/industries/law-firms`: added owner-confirmed pricing section ($95/user/month, min 5, 1-year, remote business hours, M365/after-hours/on-site billed separately, free on-site if not fixable remotely, custom billing under 5 users) and free assessment details (on site within 300 km of Abbotsford, or remote). Added two FAQ entries (cost, on-site assessment) to visible FAQ and FAQPage JSON-LD. Main CTA is now "Book a free IT assessment" plus "Call (236) 258-3060" in body and bottom CTA.
- Sitemap lastmod bumped for law-firms and dental (dental was stale vs 2026-10-13 edit).
- Target keywords: law firm IT support cost BC, managed IT law firm Abbotsford, IT assessment law office.
- Next steps: `/industries/veterinary` only if distinct; genuinely local content for location pages (check other logs first); stale lastmods on blog/location pages; owner to review Law Society wording and TODOs.

## 2026-10-15
- Audit: 0 errors at start (49 mostly lastmod warnings).
- New vertical page `/industries/veterinary` (Service + FAQPage + Breadcrumb JSON-LD): distinct angle on clinical equipment networks (digital X-ray, ultrasound, lab analyzers), image archive backups, practice software, kennel/surgery environments, mobile/satellite sites. Owner-confirmed pricing (incl. custom billing under 5 users) and free assessment facts used; no clients, stats or product names. Owner confirmed (follow-up): supports all major veterinary software, now stated on the page, TODO removed; College of Veterinarians of BC referenced generally).
- Linked from `industries.html`, medical-clinics, dental, allied-health; added to `sitemap.xml`; bumped lastmod for those pages.
- Target keywords: IT support veterinary clinic BC, animal hospital IT Lower Mainland, vet clinic managed IT Abbotsford.
- Next steps: genuinely local content for location pages (check other logs first); stale lastmods on blog/location pages; owner to resolve TODOs (vet software, Law Society wording).

## 2026-10-16
- Audit: 0 errors at start (50 mostly lastmod warnings); 0 errors at end.
- `/locations/abbotsford`: shortened title/description; added owner-confirmed pricing section, free IT assessment section (within 300 km of Abbotsford, or remote), links to all five healthcare/legal industry pages plus the EMR backup and Clio blog posts, FAQ section with FAQPage JSON-LD, and CTAs "Book a free IT assessment" + phone. No invented local facts.
- Sitemap lastmod bumped for abbotsford.
- Target keywords: managed IT Abbotsford, IT support Abbotsford BC, IT support clinics Abbotsford, law firm IT Abbotsford.
- Next steps: same treatment (pricing, assessment, vertical links, FAQ) for chilliwack/mission/langley/surrey, keeping each genuinely distinct (needs owner-supplied local facts, see TODO); stale blog/location lastmods; owner to resolve TODOs.

## 2026-10-17
- Audit: 0 errors at start (51 mostly lastmod warnings).
- `/locations/chilliwack`: shortened title/description; added owner-confirmed pricing section, free IT assessment section (within 300 km of Abbotsford, or remote), links to all five healthcare/legal industry pages plus the EMR backup and Clio posts, FAQ with FAQPage JSON-LD (stated honestly that there is no Chilliwack office), CTAs "Book a free IT assessment" + phone. No invented local facts.
- Sitemap lastmod bumped for chilliwack.
- Target keywords: managed IT Chilliwack, IT support Chilliwack BC, clinic IT Chilliwack, law firm IT Chilliwack.
- Next steps: same treatment for mission/langley/surrey (then others); stale blog/location lastmods; owner-supplied local facts would make these pages more distinct; owner to resolve TODOs.

## 2026-10-18
- Audit: 0 errors at start (51 mostly lastmod warnings); 0 errors at end.
- `/locations/mission`: shortened title/description; added owner-confirmed pricing section, free IT assessment section (within 300 km of Abbotsford, or remote), links to all five healthcare/legal industry pages plus the EMR backup and Clio posts, FAQ with FAQPage JSON-LD (honest that there is no Mission office), CTAs "Book a free IT assessment" + phone. No invented local facts.
- Sitemap lastmod bumped for mission.
- Target keywords: managed IT Mission BC, IT support Mission BC, clinic IT Mission, law firm IT Mission.
- Next steps: same treatment for langley/surrey (then maple-ridge and others); stale blog/location lastmods; owner-supplied local facts would make these pages more distinct; owner to resolve TODOs.

## 2026-10-19
- Audit: 0 errors at start (51 mostly lastmod/length warnings).
- (Mission was already done and merged on 2026-10-18; this run took the next item.)
- `/locations/langley`: shortened title/description; added owner-confirmed pricing section, free IT assessment section (within 300 km of Abbotsford, or remote), links to all five healthcare/legal industry pages plus the EMR backup and Clio posts, FAQ with FAQPage JSON-LD (honest that there is no Langley office), CTAs "Book a free IT assessment" + phone. Existing drive-time and sector copy kept; no new local facts invented.
- Sitemap lastmod bumped for langley.
- Target keywords: managed IT Langley BC, IT support Langley BC, clinic IT Langley, law firm IT Langley.
- Next steps: same treatment for surrey, then maple-ridge and others; stale blog/location lastmods; owner-supplied local facts would make these pages more distinct; owner to resolve TODOs.

## 2026-10-20
- Audit: 0 errors at start (50 mostly lastmod warnings).
- `/locations/surrey`: shortened title/description; added owner-confirmed pricing section, free IT assessment section (within 300 km of Abbotsford, or remote), links to all five healthcare/legal industry pages plus the EMR backup and Clio posts, FAQ with FAQPage JSON-LD (honest that there is no Surrey office), CTAs "Book a free IT assessment" + phone. Kept existing drive-time/sector copy; no new local facts invented.
- Sitemap lastmod bumped for surrey.
- Target keywords: managed IT Surrey BC, IT support Surrey BC, clinic IT Surrey, law firm IT Surrey.
- Next steps: same treatment for maple-ridge, then vancouver/burnaby/new-westminster/north-vancouver; stale blog/location lastmods; owner-supplied local facts would make these pages more distinct; owner to resolve TODOs.

## 2026-10-21
- Audit: 0 errors at start (49 warnings).
- `/locations/maple-ridge`: shortened title/description; added owner-confirmed pricing section, free IT assessment section (within 300 km of Abbotsford, or remote), links to all five healthcare/legal industry pages plus the EMR backup and Clio posts, FAQ with FAQPage JSON-LD (honest that there is no Maple Ridge office), CTAs "Book a free IT assessment" + phone. Kept existing drive-time/sector copy; no new local facts invented.
- Sitemap lastmod bumped for maple-ridge.
- Target keywords: managed IT Maple Ridge BC, IT support Maple Ridge BC, clinic IT Maple Ridge, law firm IT Maple Ridge.
- Next steps: same treatment for vancouver/burnaby/new-westminster/north-vancouver; stale blog/location lastmods; owner-supplied local facts would make these pages more distinct; owner to resolve TODOs.

## 2026-10-22
- Audit: 0 errors at start (47 mostly lastmod warnings).
- `/locations/vancouver`: shortened title/description; added owner-confirmed pricing section, free IT assessment section (within 300 km of Abbotsford, or remote), links to all five healthcare/legal industry pages plus the EMR backup and Clio posts, FAQ with FAQPage JSON-LD (honest that there is no Vancouver office), CTAs "Book a free IT assessment" + phone. Kept existing travel-time copy; no new local facts invented.
- Sitemap lastmod bumped for vancouver.
- Target keywords: managed IT Vancouver BC, IT support Vancouver BC, clinic IT Vancouver, law firm IT Vancouver.
- Next steps: same treatment for burnaby/new-westminster/north-vancouver; stale blog/location lastmods; owner-supplied local facts would make these pages more distinct; owner to resolve TODOs.

## 2026-10-25
- Audit: 0 errors at start (46 mostly lastmod warnings).
- `/locations/burnaby`: shortened title/description; added owner-confirmed pricing section, free IT assessment section (within 300 km of Abbotsford, or remote), links to all five healthcare/legal industry pages plus the EMR backup and Clio posts, FAQ with FAQPage JSON-LD (honest that there is no Burnaby office), CTAs "Book a free IT assessment" + phone. Kept existing travel-time copy; no new local facts invented.
- Sitemap lastmod bumped for burnaby.
- Target keywords: managed IT Burnaby BC, IT support Burnaby BC, clinic IT Burnaby, law firm IT Burnaby.
- Next steps: same treatment for new-westminster and north-vancouver; stale blog/location lastmods; owner-supplied local facts would make these pages more distinct; owner to resolve TODOs.

## 2026-10-26
- Audit: 0 errors at start (44 mostly lastmod warnings); 0 errors at end.
- `/locations/new-westminster`: shortened title/description; added owner-confirmed pricing section, free IT assessment section (within 300 km of Abbotsford, or remote), links to all five healthcare/legal industry pages plus the EMR backup and Clio posts, FAQ with FAQPage JSON-LD (honest that there is no New Westminster office), CTAs "Book a free IT assessment" + phone. Kept existing intro and travel-time copy; no new local facts invented.
- Sitemap lastmod bumped for new-westminster.
- Target keywords: managed IT New Westminster BC, IT support New Westminster, clinic IT New Westminster, law firm IT New Westminster.
- Next steps: same treatment for north-vancouver; stale blog/location lastmods; owner-supplied local facts would make these pages more distinct; owner to resolve TODOs.

## 2026-10-27
- Audit: 0 errors at start (43 mostly lastmod warnings); 0 errors at end.
- `/locations/north-vancouver`: shortened title/description; added owner-confirmed pricing section, free IT assessment section (within 300 km of Abbotsford, or remote), links to all five healthcare/legal industry pages plus the EMR backup and Clio posts, FAQ with FAQPage JSON-LD (honest that there is no North Vancouver office), CTAs "Book a free IT assessment" + phone. Kept existing travel-time copy; no new local facts invented. Left out the "custom billing under 5 users" line used on earlier pages, as it is not an owner-confirmed fact.
- Sitemap lastmod bumped for north-vancouver.
- Target keywords: managed IT North Vancouver BC, IT support North Vancouver, clinic IT North Vancouver, law firm IT North Vancouver.
- Next steps: all main city pages now have the treatment (consider removing the "custom billing" sentence from earlier pages unless owner confirms); remaining ideas: a new blog post (e.g. IT support cost for a dental office in Surrey), stale blog/location lastmods, add Coquitlam/Richmond/Delta only with genuinely unique content; owner to resolve TODOs.

## 2026-10-28
- Audit: 0 errors at start (40 warnings, mostly lastmod); 0 errors at end.
- New blog post `/blog/dental-office-it-support-cost-bc` (~1,250 words): "How much does IT support cost for a dental office in BC?" Uses only owner-confirmed pricing ($95/user/month, 5-user minimum, 1-year agreement, Microsoft 365 / after-hours / on-site billed separately, free on-site if not remotely fixable) with example budgets for 5/8/12/15 users (plain multiplication), a "what to ask any provider" checklist, free-assessment CTA. Added TODO owner comments (how sub-minimum users are counted, project quoting, response-time targets).
- Added to `blog/index.html` (list + JSON-LD) and `sitemap.xml`; linked from `/industries/dental` (bumped its lastmod).
- Target keywords: dental office IT support cost BC, managed IT dental office, IT support dentist Surrey/Vancouver.
- Next steps: similar cost posts for physio/allied health and law firms; link the new post from Surrey/Vancouver/Burnaby pages; stale blog/location lastmods; consider removing the "custom billing under 5 users" line on earlier location pages unless owner confirms; owner to resolve TODOs.

## 2026-10-29
- Audit: 0 errors at start (41 warnings, mostly lastmod); 0 errors at end.
- New blog post `/blog/law-firm-it-support-cost-bc` (~1,300 words): "How much does IT support cost for a law firm in BC?" Uses only owner-confirmed pricing ($95/user/month, 5-user minimum, 1-year agreement, Microsoft 365 / after-hours / on-site billed separately, free on-site if not remotely fixable) with 5/8/12/20-user budgets (plain multiplication), law-firm-specific considerations (confidentiality, trust-account fraud, deadlines), a provider checklist and free-assessment CTA. TODO owner comments: sub-minimum/part-time user counting, project quoting.
- Added to `blog/index.html` (list + JSON-LD) and `sitemap.xml`; linked from `/industries/law-firms`; bumped lastmod for blog index and law-firms.
- Target keywords: law firm IT support cost BC, managed IT for law firms, IT support lawyers Vancouver/Surrey.
- Next steps: cost post for physio/allied health; link the dental and law-firm cost posts from Surrey/Vancouver/Burnaby pages; stale blog/location lastmods; remove "custom billing under 5 users" line on earlier location pages unless owner confirms; owner to resolve TODOs.

## 2026-10-30
- Audit: 0 errors at start (40 warnings, mostly lastmod); 0 errors at end.
- New blog post `/blog/allied-health-clinic-it-support-cost-bc` (~1,250 words): "How much does IT support cost for a physio, chiro or counselling clinic in BC?" Uses only owner-confirmed pricing ($95/user/month, 5-user minimum, 1-year agreement, Microsoft 365 / after-hours / on-site billed separately, free on-site if not remotely fixable) with 5/8/10/15-user budgets (plain multiplication), allied-health specifics (shared rooms, confidential notes, virtual care), provider checklist and free-assessment CTA. TODO owner comments: sub-minimum/part-time/rented-room user counting, project quoting, response times.
- Added to `blog/index.html` (list + JSON-LD) and `sitemap.xml`; linked from `/industries/allied-health`; bumped lastmod for blog index and allied-health.
- Target keywords: physiotherapy clinic IT support cost BC, chiropractor IT support, counselling clinic managed IT.
- Next steps: link the three cost posts from Surrey/Vancouver/Burnaby pages; veterinary cost post; stale blog/location lastmods; remove "custom billing under 5 users" line on allied-health and earlier location pages unless owner confirms; owner to resolve TODOs.

## 2026-11-02
- Audit: 0 errors at start (41 warnings, mostly lastmod); 0 errors at end.
- New blog post `/blog/veterinary-clinic-it-support-cost-bc` (~1,300 words): "How much does IT support cost for a veterinary clinic in BC?" Owner-confirmed pricing only ($95/user/month, 5-user minimum, 1-year agreement, Microsoft 365 / after-hours / on-site billed separately, free on-site if not remotely fixable), 5/8/12/15-user budgets (plain multiplication), vet-specific points (imaging archive backups, PIPA, shared workstations), provider checklist, free-assessment CTA. TODO owner comments: sub-minimum/locum counting, project quoting, response times.
- Added to `blog/index.html` (list + JSON-LD) and `sitemap.xml`; linked from `/industries/veterinary`.
- Cleanup: removed the unconfirmed "custom billing for fewer than 5 users" sentences from all industries and location pages (incl. FAQ JSON-LD where present); fixed a self-link in the allied-health cost post (now links to the dental cost post). Bumped sitemap lastmod for affected industry pages and blog index.
- Target keywords: veterinary clinic IT support cost BC, managed IT for veterinary clinics, vet clinic IT Fraser Valley/Lower Mainland.
- Next steps: link the cost posts from Surrey/Vancouver/Burnaby pages; stale blog/location lastmods; sitemap lastmods for location pages touched today; possible posts: Law Society of BC cloud/e-mail security, secure e-fax for clinics; owner to resolve TODOs.

## 2026-11-03
- Audit: 0 errors at start (53 warnings, mostly lastmod/long titles on other pages); 0 errors at end.
- New blog post `/blog/secure-efax-bc-clinics` (~1,300 words): "Secure e-fax for BC clinics: what to check before you switch". Seven-point vendor checklist (encryption, storage location, individual logins/MFA, role access, audit log, retention, portability), common mistakes, switchover plan, misdirected-fax procedure. No vendors named as recommended; owner-confirmed pricing/assessment facts only. TODO owner comments: preferred e-fax vendors, EMR integration experience.
- Added to `blog/index.html` (list + JSON-LD) and `sitemap.xml`; linked from `/industries/medical-clinics`; bumped lastmod for blog index and medical-clinics.
- Target keywords: secure e-fax BC clinic, e-fax for medical clinics, clinic fax privacy, PIPA fax.
- Next steps: link the cost posts from Surrey/Vancouver/Burnaby pages; Law Society of BC email security post; long blog titles (audit warnings) on older posts; owner to resolve TODOs.

## 2026-11-04
- Audit: 0 errors at start (55 warnings, mostly lastmod/long titles on other pages); 0 errors at end.
- New blog post `/blog/law-firm-email-security-bc` (~1,300 words): "Law firm email security in BC: stopping phishing and payment-redirection fraud". Seven steps (MFA, SPF/DKIM/DMARC, filtering, call-back rule for payment instructions, secure document sending, mailbox-takeover monitoring, staff reminders), compromise-response list, checklist, FAQ. Owner-confirmed pricing only; no statistics invented. TODO owner comments: supported email platforms, current Law Society trust-accounting and breach-notification guidance.
- Added to `blog/index.html` (list + JSON-LD) and `sitemap.xml`; linked from `/industries/law-firms`; bumped lastmod for blog index and law-firms.
- Target keywords: law firm email security BC, lawyer phishing protection, payment redirection fraud law firm.
- Next steps: link the cost posts from Surrey/Vancouver/Burnaby pages; long blog titles on older posts; stale blog lastmods; EMR/clinic email-security post; owner to resolve TODOs.

## 2026-11-05
- Audit: 0 errors at start (56 warnings, mostly lastmod); 0 errors at end.
- Internal linking: added a "More guides" line to `/locations/surrey` (dental cost, allied-health cost, secure e-fax), `/locations/vancouver` (law-firm cost, law-firm email security, secure e-fax) and `/locations/burnaby` (dental cost, veterinary cost, law-firm cost). Bumped sitemap lastmod for those three.
- Target keywords: supports managed IT/clinic IT/law firm IT Surrey, Vancouver, Burnaby via topical internal links.
- Next steps: same links on remaining location pages; EMR/clinic email-security post; long blog titles and stale blog lastmods on older posts; owner to resolve TODOs.

## 2026-11-09
- Audit: 0 errors at start (53 warnings, mostly lastmod); 0 errors at end.
- Internal linking: added a "More guides" line (three relevant cost/security posts each) to `/locations/` abbotsford, chilliwack, langley, maple-ridge, mission, new-westminster and north-vancouver. Surrey, Vancouver and Burnaby already had it, so all main city pages now link to the vertical posts. Bumped sitemap lastmod for the seven pages.
- Target keywords: managed IT / clinic IT / law firm IT for each city via topical internal links.
- Next steps: EMR/clinic email-security post; long titles and stale lastmods on older blog posts; owner to resolve TODOs.

## 2026-11-10
- Audit: 0 errors at start (47 warnings, mostly lastmod); 0 errors at end.
- New blog post `/blog/clinic-email-security-bc` (~1,250 words): "Clinic email security in BC: protecting patient information in the inbox". Seven steps (individual accounts + MFA, what must not go by ordinary email, SPF/DKIM/DMARC, filtering, misdirected-message controls, takeover monitoring, staff reminders), retention/departing staff, checklist, FAQ. Owner-confirmed pricing only; no statistics. TODO owner comments: PIPA/PIPEDA and college email guidance, encrypted-email options, data-residency review, breach-notification wording.
- Added to `blog/index.html` (list + JSON-LD) and `sitemap.xml`; linked from `/industries/medical-clinics` (new bullet); bumped lastmod for blog index and medical-clinics.
- Target keywords: clinic email security BC, medical clinic phishing protection, PIPA email patient information.
- Next steps: long titles and stale lastmods on older blog posts; physiotherapy/counselling-specific email notes; owner to resolve TODOs.

## 2026-11-11
- Audit: 0 errors at start (46 warnings, mostly lastmod); 0 errors at end (43 warnings).
- New vertical landing page `/industries/optometry` (~1,840 words): "IT support for optometry clinics in BC". Covers diagnostic equipment (OCT, fundus/retinal cameras, visual fields, auto-refractors) and EMR integration, image-archive storage and backups, dispensary/POS network segmentation, privacy safeguards, secure referrals/e-fax, ransomware readiness, new builds. Uses the existing on-site fact (founder's optometry builds up to $40,000, linked case study) and owner-confirmed pricing/assessment facts only. Service + FAQPage + BreadcrumbList JSON-LD. TODO owner comments: which optometry EMR products the team has supported; how shared pretest/dispensary logins and part-time optometrists count as users.
- Linked from `industries.html` (new button), medical-clinics, dental, allied-health and veterinary "Also see" lists, the healthcare list on all 10 main location pages, and the optometry setup-cost post.
- Title fixes: `industries.html` (73 → 58 chars, now general since optometry has its own page) and `/blog/optometry-clinic-it-setup-cost` (93 → 55 chars).
- Sitemap: added `/industries/optometry`; bumped lastmod for the hub, the five industry pages touched, the optometry post and the 10 location pages.
- Target keywords: optometry clinic IT support BC, optometrist IT support Vancouver/Surrey/Abbotsford, OCT EMR integration, eye clinic managed IT.
- Next steps: long titles and stale lastmods on remaining healthcare blog posts (pipeda-compliance-clinic-it, five-clinic-security-gaps); optometry-specific blog post (e.g. backing up OCT/retinal image archives); `/industries/counselling` or physiotherapy-specific page; owner to resolve TODOs.

## 2026-11-12
- Audit: 0 errors at start (42 warnings, mostly lastmod); 0 errors at end (39 warnings).
- New vertical landing page `/industries/counselling` (~1,700 words of content): "IT support for counselling and psychology practices in BC". Written for group practices of counsellors, psychologists, social workers and therapists: cloud practice-software account security and roles, private video sessions, encrypted managed devices, home offices, shared-suite networks, email, contractor on/offboarding, backups for files outside the platform, ransomware readiness. Owner-confirmed pricing/assessment facts only; Service + FAQPage + BreadcrumbList JSON-LD. TODO owner comments: which counselling practice-management platforms the team has supported (Jane, Owl Practice, SimplePractice named only as examples in the comment); how part-time/contract clinicians count as users and whether there is any option for solo practitioners below the 5-user minimum.
- Linked from `industries.html` (new button), allied-health (in-body pointer + Also see), medical-clinics, dental, optometry and veterinary "Also see" lists, the healthcare list on all 10 main location pages (one new list item each, no other location content changed), and the allied-health cost post's sidebar.
- Title fix: `/blog/pipeda-compliance-clinic-it` (76 → 63 chars).
- Sitemap: added `/industries/counselling`; bumped lastmod for every page touched.
- Target keywords: IT support counselling practice BC, psychologist IT support Vancouver, therapy practice cybersecurity, secure telehealth setup counsellors, managed IT for group counselling practice.
- Next steps: `five-clinic-security-gaps` stale lastmod/review; optometry blog post (backing up OCT/retinal image archives); physiotherapy-specific page or post; counselling blog post (e.g. "Securing a home office for BC counsellors"); owner to resolve TODOs.

## 2026-11-13
- Audit: 0 errors at start (39 warnings, mostly lastmod); 0 errors at end (38 warnings).
- New blog post `/blog/counsellor-home-office-security-bc` (~1,800 words): "How to secure a home office for BC counsellors and therapists". Seven steps (practice-only encrypted managed device, keeping records in the practice platform/no personal cloud sync/MFA, home network and router basics with guest network, physical room privacy, video platform settings, email/phone habits, lost-laptop/break-in plan), clinician checklist that doubles as a contractor device standard, FAQ. Owner-confirmed pricing/assessment facts only; no statistics or vendor recommendations. TODO owner comments: college/association home-practice guidance to cite, whether a home-office firewall/access-point package is offered and its price, BC breach-notification specifics.
- Added to `blog/index.html` (list + JSON-LD) and `sitemap.xml`; linked from `/industries/counselling` ("Safe home offices" bullet); bumped lastmod for blog index and counselling page.
- Sitemap fix: `/blog/five-clinic-security-gaps` lastmod 2026-09-22 → 2026-10-11 (matches its last commit; clears an audit warning).
- Target keywords: counsellor home office security BC, therapist working from home privacy, secure telehealth home office, PIPA home office counselling.
- Next steps: optometry blog post (backing up OCT/retinal image archives); physiotherapy-specific page or post; stale lastmods on `emr-backup-best-practices-bc-clinics` and `it-requirements-new-law-firm-bc`; owner to resolve TODOs.

## 2026-11-13 (second run, PR #84)
- Audit: 0 errors at start (39 warnings, mostly lastmod/long titles on pages owned by other routines); 0 errors at end (39 warnings).
- New blog post `/blog/law-firm-remote-work-security-bc` (~1,900 words): "Remote work security for BC law firms: a practical checklist". Covers firm-issued vs personal devices, full-disk encryption and device management, MFA, VPN/remote desktop vs cloud access (never exposing RDP), home network baseline, printing/paper/confidential calls, keeping files out of personal accounts, backups outside the practice platform, lost-device and departing-staff steps, a one-page policy, checklist and FAQ. Owner-confirmed pricing/assessment facts only; no statistics. TODO owner comments: specific Law Society of BC remote-work/cloud resources to link, notification guidance, and whether encryption/device management/endpoint protection are included in the $95 plan.
- Added to `blog/index.html` (list + JSON-LD) and `sitemap.xml`; linked from `/industries/law-firms` and the law-firm email-security post.
- Fix: `/blog/law-firm-email-security-bc` linked to itself with "vetting cloud practice software" anchor text; now points to `/blog/clio-law-society-bc-security`.
- Sitemap lastmod bumped for blog index, law-firms and the email-security post.
- Target keywords: law firm remote work security BC, lawyers working from home confidentiality, law firm VPN/laptop encryption, Law Society BC remote work.
- Next steps: link the remote-work post from Vancouver/Surrey location pages; optometry blog post (backing up OCT/retinal image archives); counselling home-office post; `five-clinic-security-gaps` stale lastmod/review; owner to resolve TODOs.

## 2026-11-15
- Audit: 0 errors at start (40 warnings, mostly lastmod); 0 errors at end (39 warnings).
- New blog post `/blog/optometry-image-backup-bc` (~2,200 words): "How to back up OCT and retinal images in an optometry clinic". Seven steps (map where each device stores originals vs what reaches the EMR, set loss/restore targets, 3-2-1 with an immutable/offline off-site copy, back up the vendor imaging database and image store together per vendor guidance, keep originals off capture computers and segment them, plan for archive growth vs retention, restore-test with a real scan), vendor question list, checklist, FAQ. Owner-confirmed pricing/assessment facts only; no statistics, storage sizes or vendors named. TODO owner comments: College of Optometrists of BC retention guidance, preferred backup platform/Canadian off-site target, whether backup storage is included in the per-user price.
- Added to `blog/index.html` (list + JSON-LD) and `sitemap.xml`; linked from `/industries/optometry` (image archive bullet), `/blog/optometry-clinic-it-setup-cost` and `/blog/emr-backup-best-practices-bc-clinics` (which also clears its stale-lastmod warning). Bumped lastmod for all four.
- Target keywords: OCT image backup, retinal image archive backup optometry, optometry clinic backup BC, eye clinic ransomware protection.
- Next steps: physiotherapy-specific page or post (e.g. physio clinic IT on Jane/booking-software security); stale lastmod on `it-requirements-new-law-firm-bc` and `clio-law-society-bc-security`; Law Society of BC cloud-computing checklist post; owner to resolve TODOs.

## 2026-11-16
- Audit: 0 errors at start (39 warnings, mostly lastmod); 0 errors at end (37 warnings).
- New blog post `/blog/law-firm-cyber-incident-response-bc` (~1,900 words): "Cyber incident response for BC law firms: the first 24 hours". What counts as an incident, five first-hour steps (log, IT provider, insurer breach line before clean-up, contain without destroying evidence, one decision-maker), three scenarios (ransomware, lost/stolen device, mailbox takeover/payment fraud), Law Society/client/privacy-law notification considerations, a one-page plan template, preventive controls, checklist, FAQ. Owner-confirmed pricing/assessment facts only; no statistics. TODO owner comments: Lawyers Indemnity Fund cyber coverage, current Law Society rule on lost records/breaches (Rule 10-4 at last check), trust-fund reporting for misdirected funds, BC PIPA/PIPEDA breach-notification specifics, how after-hours incident response is handled/billed.
- Added to `blog/index.html` (list + JSON-LD) and `sitemap.xml`; linked from `/industries/law-firms`, `/blog/law-firm-email-security-bc` (checklist), `/blog/it-requirements-new-law-firm-bc` (incident-planning section) and `/blog/clio-law-society-bc-security` (vendor incident question). Bumped lastmod/dateModified for those pages, which clears the stale-lastmod warnings on the Clio and new-firm posts.
- Fix: `/blog/law-firm-email-security-bc` step 5 linked to itself for "vetting cloud practice software"; now points to `/blog/clio-law-society-bc-security`.
- Target keywords: law firm cyber incident response BC, law firm data breach what to do, lawyer stolen laptop Law Society BC, law firm ransomware response.
- Next steps: physiotherapy-specific post (e.g. securing Jane/booking software in a physio clinic); clinic version of the incident-response guide (EMR/ransomware first 24 hours); owner to resolve TODOs.

## 2026-11-17
- Audit: 0 errors at start (37 warnings, mostly lastmod); 0 errors at end (36 warnings).
- New blog post `/blog/clinic-cyber-incident-response-bc` (~2,300 words of content): "Cyber incident response for BC clinics: the first 24 hours". Healthcare counterpart to the law-firm guide, with clinic-specific content: what counts as an incident (misdirected fax, record snooping, vendor breach), five first-hour steps, a downtime procedure for continuing patient care (offline schedule, paper forms, clinician triage rule, known-clean devices, cloud EMR vs local outage), three scenarios (ransomware/EMR server down incl. vendor restore and imaging equipment, lost/stolen device, hacked mailbox or misdirected fax), notification considerations (PIPA/OIPC BC, colleges, Doctors of BC, patients, staff/locums), a one-page plan, preventive controls, checklist, FAQ. Owner-confirmed pricing/assessment facts only; no statistics. TODO owner comments: cyber-coverage guidance for clinics, current BC PIPA breach-notification requirements, specific college guidance links, Doctors of BC resources, after-hours incident response billing.
- Added to `blog/index.html` (list + JSON-LD) and `sitemap.xml`; linked from `/industries/medical-clinics` (ransomware bullet), `/blog/five-clinic-security-gaps` (closing paragraph; dateModified updated, clears its stale-lastmod warning) and `/blog/law-firm-cyber-incident-response-bc` (cross-link). Bumped lastmod for all.
- Target keywords: clinic cyber incident response BC, medical clinic ransomware what to do, EMR down downtime procedure, clinic privacy breach BC, misdirected fax breach.
- Next steps: physiotherapy-specific post (e.g. securing Jane/booking software in a physio clinic); link the new post from dental/allied-health/veterinary industry pages; long titles on older non-vertical blog posts; owner to resolve TODOs.

## 2026-11-18
- Audit: 0 errors at start (36 warnings, mostly lastmod on pages owned by other routines); 0 errors at end (36 warnings, 82 pages).
- New blog post `/blog/physio-clinic-booking-software-security-bc` (~1,850 words): "How to secure booking and charting software in a BC physio clinic". Vendor vs clinic shared responsibility, then eight steps: individual logins with MFA (including front-desk switching), role-based permissions and few admins, contractor/locum/room-renter on- and offboarding with a quarterly user review, device standards (clinic and personal), controlling exports and downloads, own data export plus a paper downtime plan, card terminals/guest Wi-Fi segmentation, audit-log warning signs. Also covers questions to ask the vendor, a checklist and an FAQ. Jane and Cliniko are named only as examples of platforms common in BC clinics, with no claim that Clearpine supports them. Owner-confirmed pricing only; no statistics. TODO owner comments: PIPA wording and physio college electronic-records guidance, contractor offboarding service and how room-renting practitioners count as users, BC PIPA breach-notification specifics.
- Added to `blog/index.html` (list + JSON-LD) and `sitemap.xml`. Linked from `/industries/allied-health` (booking/charting bullet), `/blog/allied-health-clinic-it-support-cost-bc` (confidential notes section; also clears its stale dateModified) and `/blog/clinic-email-security-bc` (staff-reminders section). Bumped lastmod/dateModified for all.
- Target keywords: physio clinic software security, Jane app security physiotherapy, physiotherapy clinic IT BC, booking software privacy BC clinic, chiropractic clinic data security.
- Next steps: link `/blog/clinic-cyber-incident-response-bc` from the dental, allied-health and veterinary industry pages; a law-firm post on the Law Society of BC cloud-computing checklist; deepen `/industries/law-firms` with a document-management/trust-accounting section; owner to resolve TODOs.

## 2026-11-19
- Audit: 0 errors at start (36 warnings, all on pages owned by other routines or older non-vertical pages); 0 errors at end (36 warnings).
- Deepened `/industries/law-firms` (~1,900 → ~2,900 words) with two new sections:
  - "Protecting your trust accounting system" (`#trust-accounting`): named logins + MFA, least privilege, a managed clean computer for releasing funds, two-person/two-channel payment confirmation, separate accounting-data backup with restore tests (locally installed products such as PCLaw), same-day offboarding.
  - "Document management: knowing where client files live" (`#document-management`): one home per matter, matter/team permissions and conflict screens, filing email to the matter, safe external sharing, scanning, closed files and retention; practice-software storage vs DMS vs Microsoft 365.
  - Two new FAQs (visible + FAQPage JSON-LD): protecting a small firm's trust accounting system; DMS vs Microsoft 365. The practice-management bullet now links to both sections.
  - TODO owner comments: Law Society of BC rule references for trust records/retention; which document management systems (if any) the team has deployed. No DMS vendor is named as supported.
- Housekeeping from the last run's next steps: `/industries/dental`, `/industries/allied-health` and `/industries/veterinary` ransomware bullets now also link `/blog/clinic-cyber-incident-response-bc`.
- Sitemap: bumped lastmod for law-firms, dental, allied-health and veterinary.
- Target keywords: law firm trust accounting security, trust account fraud prevention BC lawyers, law firm document management BC, PCLaw backup, IT support for law firms BC.
- Next steps: blog post on the Law Society of BC cloud-computing checklist; blog post on law-firm document management (SharePoint vs DMS for small BC firms); deepen `/industries/medical-clinics` with an EMR-specific section (OSCAR Pro, Accuro, PS Suite, Med Access hosting models); owner to resolve TODOs.

## 2026-11-21
- Audit: 0 errors at start (36 warnings, all on pages owned by other routines or older non-vertical pages); 0 errors at end (36 warnings, 84 pages).
- Deepened `/industries/medical-clinics` (~1,200 → ~1,960 words of body content), following the 2026-11-19 next step:
  - "Your EMR's hosting model decides what your IT has to cover" (`#emr-hosting`): vendor-hosted cloud EMR (what the clinic still owns: accounts/MFA, charting devices, internet redundancy, scanners/printers/e-fax/downloads, vendor backup and data-export questions), EMR on a local server (vendor-coordinated patching, vendor-supported database backups with restore tests, VPN/MFA instead of open RDP, UPS and physical security, planning a move to hosted), third-party hosting (contract questions), and provincial-system connections (PharmaNet/CareConnect, stated generically). OSCAR Pro, Accuro, PS Suite and Med Access are named only as examples; no claim is made about which hosting model each product uses. The EMR bullet now links to the section.
  - "Physicians, locums and shared workstations" (`#locums`): locum checklist with end-dated access, private switching on shared computers, personal-device rule, quarterly access review.
  - "What managed IT costs" (`#pricing`): owner-confirmed pricing and free-assessment facts only.
  - Four new FAQs (visible + FAQPage JSON-LD): cloud EMR responsibilities, locum access, cost, on-site assessment.
  - CTAs: in-body "Book a free IT assessment" + "Call (236) 258-3060"; the bottom CTA now leads with "Book a free IT assessment" (was call + contact).
  - TODO owner comments: which EMR products/hosting models the team has supported; PharmaNet/CareConnect experience; how part-time physicians, locums and shared front-desk logins count as users.
- Fix: the secondary "Call" button on `/industries/law-firms` (and the new one on medical-clinics) used the unstyled class `btn-ghost`; changed to the existing `btn-outline`.
- Sitemap: bumped lastmod for medical-clinics and law-firms.
- Target keywords: IT support for medical clinics BC, EMR hosting cloud vs server clinic, OSCAR Pro / Accuro IT support, locum EMR access, managed IT cost medical clinic.
- Next steps: blog post on the Law Society of BC cloud-computing checklist; blog post on law-firm document management (SharePoint vs DMS for small BC firms); blog post "Moving your clinic's EMR from a local server to the cloud" (link from `#emr-hosting`); owner to resolve TODOs.

## 2026-11-22
- Audit: 0 errors at start (36 warnings, all on pages owned by other routines or older non-vertical pages); 0 errors at end (36 warnings, 86 pages).
- Checked open PRs first: #97 and #99 both deepen `/industries/medical-clinics` with an EMR hosting section (owner should merge one and close the other), and #84 (law-firm remote work post) is still open, so neither topic was repeated.
- New blog post `/blog/law-firm-document-management-bc` (~2,200 words): "SharePoint, Clio or a DMS? Document management for small BC law firms". Covers why one home for client files matters (confidentiality, conflict screens, backups, completeness, retention), then three options: practice-software storage (Clio, Actionstep, LEAP named as examples; PCLaw as a locally installed product), Microsoft 365/SharePoint (structure, library-level permissions, external sharing, OneDrive, version history, retention, separate backup), and a legal DMS (profiling, email filing, ethical walls, cost, migration). Also a comparison table, seven decision questions, security settings that apply whichever option you choose, migration steps, a checklist and an FAQ. Owner-confirmed pricing only; no statistics, and no DMS named as supported. TODO owner comments: SharePoint design/migration as a fixed-scope project and whether Microsoft 365 backup is included in the $95 price; which legal DMS products (if any) the team has deployed; a Law Society of BC file-retention reference.
- Added to `blog/index.html` (list + JSON-LD) and `sitemap.xml`. Linked from `/industries/law-firms` (document-management section) and `/blog/it-requirements-new-law-firm-bc` (section 3; dateModified updated). Bumped lastmod for those and the blog index.
- Target keywords: law firm document management BC, SharePoint for law firms, Clio document storage vs SharePoint, legal DMS small firm, law firm file retention IT.
- Next steps: once #84 merges, cross-link the remote-work post from the new document-management post; deepen `/industries/dental` (practice-management software, imaging sensors and X-ray workstations) or create `/industries/chiropractic`; a law-firm post on secure client portals/e-signature; owner to resolve TODOs.

## 2026-11-23
- Audit: 0 errors at start (36 warnings, all on pages owned by other routines or older non-vertical pages); 0 errors at end.
- Checked open PRs first: #97/#99 (medical-clinics EMR), #101 (law-firm document management) and #84 (law-firm remote work) are still open, so those topics were not repeated. Followed the 2026-11-22 next step instead.
- Deepened `/industries/dental` (~1,850 → ~2,700 words) with three new sections:
  - "Imaging: sensors, pans, CBCT and intraoral scanners" (`#imaging`): mapping every image store for backups, controlled updates on capture workstations, planning storage and off-site capacity before a CBCT unit arrives, named MFA accounts for lab/aligner scanner portals, keeping imaging off guest Wi-Fi. The imaging bullet now links to it.
  - "Dentists, hygienists, associates and the front desk" (`#accounts`): individual role-based practice-software logins, idle lock on shared operatory computers, end-dated associate/locum access, MFA on email.
  - "Card terminals, phones and the waiting room" (`#front-desk`): segmentation of payment terminals and patient Wi-Fi, internet-outage planning.
  - Two new FAQs (visible + FAQPage JSON-LD): backing up CBCT and X-ray images; shared logins for hygienists/front desk.
  - TODO owner comments: CBCT storage guidance only if from the team's own installs; how part-time hygienists, associates and shared front-desk positions count toward the per-user price.
- Sitemap: bumped lastmod for `/industries/dental`.
- Target keywords: dental office IT support BC, CBCT storage backup, dental imaging IT support, dental X-ray sensor not detected after update, dental office network security, IT support for orthodontists.
- Next steps: dental imaging backup blog post (counterpart to the optometry image-backup guide, linking `#imaging`); `/industries/chiropractic` or a chiro/massage section on allied-health; law-firm post on secure client portals/e-signature; once #84 and #101 merge, cross-link them; owner to resolve TODOs and clear the open-PR backlog.

## 2026-11-24
- Audit: 0 errors at start (36 warnings, all on pages owned by other routines or older non-vertical pages); 0 errors at end (36 warnings, 87 pages).
- Checked open PRs first (#97/#99 medical-clinics EMR, #101 law-firm document management, #84 law-firm remote work still open); none overlap. Followed the 2026-11-23 next step.
- New blog post `/blog/dental-imaging-backup-bc` (~2,300 words): "How to back up dental X-rays, pans and CBCT scans in a BC dental office". Dental-specific counterpart to the optometry image-backup guide: why the practice-software backup often excludes images (bridges to separate imaging programs), mapping every image source (sensors, plate scanners, pan/ceph and CBCT workstations, intraoral cameras, intraoral scanner cloud portals, photo folders), recovery targets, 3-2-1 with an immutable/offline off-site copy, backing up imaging database + image store together and documenting paths/drive letters/bridge settings/drivers, a CBCT capacity plan (storage, upload window, secure sharing with specialists), capture-computer risks, restore testing incl. CBCT, image migration when changing software, vendor questions, checklist, FAQ. Owner-confirmed pricing/assessment facts only; no statistics, storage figures or vendors named. TODO owner comments: CDSBC record-keeping/retention guidance wording, preferred backup platform/Canadian off-site target, CBCT storage figures (only from own installs), whether backup storage is included in the per-user price.
- Added to `blog/index.html` (list + JSON-LD) and `sitemap.xml`. Linked from `/industries/dental` (#imaging "know where every image is stored" bullet), `/blog/dental-office-it-support-cost-bc` (backups question; dateModified updated) and `/blog/optometry-image-backup-bc` (cross-link; dateModified updated). Bumped lastmod for all, plus the blog index.
- Target keywords: dental X-ray backup, CBCT storage backup, dental imaging backup BC, dental office backup ransomware, intraoral scan storage, dental server backup.
- Next steps: `/industries/chiropractic` or a chiro/massage section on allied-health; law-firm post on secure client portals/e-signature; once #84, #97/#99 and #101 merge, cross-link them; owner to resolve TODOs and clear the open-PR backlog (several older daily PRs are duplicates and could be closed).

## 2026-11-25
- Audit: 0 errors at start (36 warnings, all on pages owned by other routines or older non-vertical pages); 0 errors at end (35 warnings, 89 pages).
- Checked open PRs first (#84, #97/#99, #101 still open); none overlap. Followed the 2026-11-24 next step.
- New vertical landing page `/industries/chiropractic` (~1,900 words): "IT support for chiropractic and massage therapy clinics in BC". Written for chiropractic offices, RMT clinics and multidisciplinary clinics, with content that is distinct from the broader allied-health page: a high-volume front desk (`#front-desk`: network segmentation for card terminals/patient Wi-Fi, locked-down check-in tablets, internet-outage fallback, waiting-room screens), direct billing and ICBC/WorkSafeBC claims portals (`#billing`: individual credentials, MFA on clinic-controlled devices, password manager, payment-change fraud checks), in-house X-ray (`#x-ray`: locating the image store, tested off-site backups, vendor-coordinated updates, secure image sharing), contractors/associates/room renters (`#contractors`), mobile/event/home-visit work, plus owner-confirmed pricing and assessment facts. Service + FAQPage (6 Qs) + BreadcrumbList JSON-LD. TODO owner comments: any factual mention of chiro/massage clients supported, which billing portals the team knows (no product named), how part-time/room-renting RMTs count as users, college electronic-records guidance links.
- Linked from `industries.html` (new button), `/industries/allied-health` (in-body pointer + Also see), medical-clinics, dental, optometry and veterinary "Also see" lists, the healthcare list on all 10 main location pages (one new list item each, nothing else changed), and the allied-health cost post's sidebar.
- Title fix: `/blog/five-clinic-security-gaps` (84 → 56 chars); dateModified updated.
- Sitemap: added `/industries/chiropractic`; bumped lastmod for every page touched.
- Target keywords: chiropractic clinic IT support BC, IT support for massage therapy clinic, RMT clinic IT Vancouver, chiropractor X-ray backup, multidisciplinary clinic IT Abbotsford, direct billing portal security.
- Next steps: law-firm post on secure client portals/e-signature; chiropractic X-ray backup or "IT for room-renting RMTs" blog post linking `/industries/chiropractic`; long titles on remaining older blog posts (`blog/index`, `managed-it-vs-inhouse-smb`); once #84, #97/#99 and #101 merge, cross-link them; owner to resolve TODOs and clear the open-PR backlog.

## 2026-11-26
- Audit: 0 errors at start (36 warnings, all on pages owned by other routines or older non-vertical pages); 0 errors at end (36 warnings, 91 pages).
- Checked open PRs first (#84 remote work, #97/#99 medical-clinics EMR, #101 law-firm document management still open); none overlap. Followed the 2026-11-25 next step.
- New blog post `/blog/law-firm-client-portal-e-signature-bc` (~2,100 words): "Secure client portals and e-signatures for small BC law firms". Why plain attachments are not enough for sensitive material; three sharing options (practice-software portal, expiring secure link, encrypted email); portal due-diligence questions (data location, client sign-in/MFA, per-matter access, audit log, revocation, upload scanning, export); portal setup baseline (verify client contact details at intake, "not shared" by default, file names, closing access at file closing, telling clients how the firm communicates); what an e-signature audit trail does and does not prove, keeping document eligibility, client identification/verification and signer confirmation separate; secure e-signature setup (named accounts, one approved service, saving certificate to matter, templates, offboarding, connected apps); spotting fake portal/signature requests; remote work; checklist; 5 FAQs (visible + FAQPage JSON-LD). No vendors named as supported; owner-confirmed pricing/assessment facts only; no statistics. TODO owner comments: which portal/file-sharing platforms the team has deployed; whether to link specific Law Society of BC guidance on e-signatures/remote commissioning; whether to cite the CIV rules by reference.
- Added to `blog/index.html` (list + JSON-LD) and `sitemap.xml`. Linked from `/industries/law-firms` (#document-management "safe external sharing" bullet), `/blog/law-firm-email-security-bc` (step 5) and `/blog/it-requirements-new-law-firm-bc` (section 8, e-signature). Bumped lastmod/dateModified for all.
- Target keywords: law firm client portal BC, secure document sharing law firm, e-signature law firm BC, lawyer e-signature security, DocuSign phishing law firm, client portal confidentiality lawyer.
- Next steps: chiropractic X-ray backup or "IT for room-renting RMTs" post linking `/industries/chiropractic`; long titles on remaining older blog posts (`blog/index`, `managed-it-vs-inhouse-smb`); once #84, #97/#99 and #101 merge, cross-link them (e.g. #101's DMS post from the new portal post); owner to resolve TODOs and clear the open-PR backlog.

## 2026-11-27
- Audit: 0 errors at start (36 warnings, all on pages owned by other routines or older non-vertical pages); 0 errors at end (36 warnings, 91 pages).
- Checked open PRs first (#84, #97/#99, #101, #109 still open). The 2026-11-26 run (#109, client portals/e-signature) is not on `main` yet, so its log entry is missing here. Avoided `/industries/medical-clinics` because #97/#99 both rewrite it.
- New blog post `/blog/medical-clinic-it-support-cost-bc` (~2,100 words): "How much does IT support cost for a medical clinic in BC?". This fills a gap, since dental, allied-health, veterinary, optometry and law firms already had cost guides but medical clinics didn't. Covers owner-confirmed pricing with example budgets for 5/8/12/20 users ($475–$1,900 a month), plus what changes cost in a medical clinic: EMR hosting model (cloud/vendor-hosted vs a server in the clinic; OSCAR Pro, Accuro, PS Suite and Med Access named only as examples), locums/residents/staff turnover, shared exam-room computers, fax/e-fax, connected equipment. Also covers what the fee should cover, what is billed on top, splitting IT costs between physicians in shared-overhead clinics, remote vs on-site, PIPA/CPSBC privacy safeguards, downtime cost, provider questions, quote comparison and a 4-question FAQ (visible + FAQPage JSON-LD). No statistics or invented facts. TODO owner comments: how locums/residents/part-time MOAs are counted, project quoting, per-physician invoice splitting, response-time targets.
- Added to `blog/index.html` (list + JSON-LD) and `sitemap.xml`. Linked from the dental, allied-health and veterinary cost posts and `/blog/emr-backup-best-practices-bc-clinics` (dateModified and lastmod bumped for all, plus the blog index).
- Target keywords: medical clinic IT support cost BC, IT support for family physicians price, EMR IT support cost, managed IT for doctors' offices Lower Mainland, clinic IT budget.
- Next steps: once #97/#99 merge, link the new cost post from `/industries/medical-clinics` (pricing section) and from the healthcare list on location pages; Richmond or Coquitlam location page only if it can have genuinely local content; chiropractic X-ray backup or room-renting RMT post; long titles on older non-vertical posts; owner to resolve TODOs and close duplicate older PRs.

## 2026-11-28
- Audit: 0 errors at start (35 warnings, all on pages owned by other routines or older non-vertical pages); 0 errors at end (35 warnings, 93 pages).
- Checked open PRs first (#84, #97/#99, #101, #109 still open); none overlap. Followed the 2026-11-25/27 next step (room-renting practitioner post).
- New blog post `/blog/multidisciplinary-clinic-shared-it-bc` (~2,000 words of content): "Sharing IT with room-renting practitioners: a guide for BC multidisciplinary clinics". Covers agreeing on records responsibility before configuring anything; shared clinic account vs separate practitioner accounts and the IT implications of each; three-network layout (clinic / practitioner / guest, card terminals apart); shared computers, printers (scan destinations, secure release, storage at lease return), front-desk named accounts + password manager, fax sorting; individual mailboxes with MFA and bank-detail-change fraud; a one-page personal device standard; arrival/departure checklists and quarterly account review; mapping backups across several systems; incident decision-making in a shared clinic; checklist; 4-question FAQ (visible + FAQPage JSON-LD). Owner-confirmed pricing/assessment facts only; no statistics, clients or vendors named. TODO owner comments: PIPA/college guidance on shared clinics, practitioner on/offboarding service and per-user counting for room renters, BC PIPA breach-notification specifics.
- Added to `blog/index.html` (list + JSON-LD) and `sitemap.xml`. Linked from `/industries/chiropractic` (#contractors), `/industries/allied-health` (booking/charting bullet) and `/blog/physio-clinic-booking-software-security-bc` (step 3; dateModified updated). Bumped lastmod for all, plus the blog index.
- Target keywords: multidisciplinary clinic IT BC, room rental clinic privacy, shared clinic Wi-Fi practitioners, independent contractor RMT clinic IT, clinic shared booking account permissions.
- Next steps: once #97/#99 merge, link the medical-clinic cost post from `/industries/medical-clinics` and location healthcare lists; once #84/#101/#109 merge, cross-link law-firm posts from `/industries/law-firms`; Richmond or Coquitlam location page only with genuinely local content; chiropractic X-ray backup post; owner to resolve TODOs and close duplicate older PRs (#39/#41, #69/#71, #97/#99).

## 2026-11-29
- Audit: 0 errors at start (35 warnings, all on pages owned by other routines or older non-vertical pages); 0 errors at end (35 warnings, 95 pages).
- Checked open PRs first (#84, #99, #101, #109 still open; #97 now closed). None covers law-firm backups.
- New blog post `/blog/law-firm-backup-bc` (~2,300 words): "How should a small BC law firm back up client files?". Covers why backups matter more for lawyers (confidentiality, record retention, deadlines, targeting), mapping every data location (practice-management software, local accounting such as PCLaw, documents, email, scans/dictation, precedents, laptops, phones), the cloud shared-responsibility model (Microsoft 365 retention vs a separate backup; vendor single-matter restores), recovery point/time targets, 3-2-1 with an immutable/offline copy, trust accounting data on its own schedule (month-end/year-end copies, restore checks, who can delete backups), email and laptops, a monthly/quarterly/yearly restore-testing routine with a written record, closed-file archiving and vendor exit/continuity, a checklist and a 6-question FAQ (visible + FAQPage JSON-LD). Owner-confirmed pricing/assessment facts only; no statistics, clients or backup vendors named. TODO owner comments: current Law Society of BC cloud/technology guidance link, trust/accounting record retention periods, which Microsoft 365 backup product (if any) the team deploys, whether backup storage is included in the per-user price, practice-continuity guidance.
- Added to `blog/index.html` (list + JSON-LD) and `sitemap.xml`. Linked from `/industries/law-firms` (backup bullet), `/blog/clio-law-society-bc-security` (checklist), `/blog/law-firm-it-support-cost-bc` (provider questions) and `/blog/law-firm-cyber-incident-response-bc` (plan section); dateModified and lastmod bumped for all, plus the blog index.
- Target keywords: law firm backup BC, how to back up client files lawyer, Clio backup, Microsoft 365 backup law firm, PCLaw backup, ransomware backup law firm, trust accounting data backup.
- Next steps: once #99 merges, link the medical-clinic cost post from `/industries/medical-clinics` and location healthcare lists; once #84/#101/#109 merge, cross-link them with the new backup post (document management ↔ closed-file archiving); Richmond or Coquitlam location page only with genuinely local content; chiropractic X-ray backup post; owner to resolve TODOs and close duplicate older PRs.

## 2026-11-30
- Audit: 0 errors at start (36 warnings, all on pages owned by other routines or older non-vertical pages); 0 errors at end (36 warnings, 96 pages).
- Checked open PRs first (#84, #99, #101, #109 still open); none touch location pages.
- Deepened `/locations/burnaby` (the location pages were all the same template with almost no local content). Added:
  - "IT in Burnaby's office towers, town centres and business parks": strata/high-rise offices around Metrotown, Brentwood and Lougheed (checking provider reach before signing a lease, building contractor rules and elevator bookings, running your own network instead of building Wi-Fi, cellular backup internet); street-front practices in the Heights and Edmonds; business parks and light industrial.
  - "Burnaby clinics" and "Burnaby law offices" subsections under the healthcare/legal list, linking `/blog/multidisciplinary-clinic-shared-it-bc`, `/blog/law-firm-backup-bc` and (in the guides line) `/blog/medical-clinic-it-support-cost-bc`.
  - Two new FAQs (visible + FAQPage JSON-LD): when to involve IT in a tower move; whether building-provided Wi-Fi is good enough for a clinic.
  - Meta/OG description rewritten with local terms (136 chars). TODO owner comments: Burnaby clients that can be mentioned by type; confirm the law-firm practice areas listed.
- Sitemap: bumped lastmod for `/locations/burnaby`.
- Target keywords: IT support Burnaby, managed IT Burnaby clinic, Metrotown office IT, Brentwood law firm IT support, Burnaby dental office IT, office move IT Burnaby.
- Next steps: give other location pages the same treatment with content that is really local to each city (Surrey: Surrey Memorial area and the City Centre/Newton/Cloverdale split; New Westminster: courthouse-adjacent law offices and the Royal Columbian area; Vancouver: Broadway corridor medical buildings near VGH); once #99 merges, link the medical-clinic cost post from `/industries/medical-clinics`; once #84/#101/#109 merge, cross-link law-firm posts; owner to resolve TODOs.

## 2026-12-01
- Audit: 0 errors at start (35 warnings, all on pages owned by other routines or older non-vertical pages); 0 errors at end (35 warnings, 97 pages).
- Checked open PRs first (#84, #99, #101, #109 and the home-support PRs); none touch `locations/new-westminster.html`. Followed the 2026-11-30 next step.
- Deepened `/locations/new-westminster` (it was the same template as the other location pages, with almost no local content). Added:
  - "IT for New Westminster's courthouse, hospital and heritage districts", with subsections on downtown/courthouse-area law offices (working securely from court: encrypted firm laptops, phone hotspot rather than public Wi-Fi, offline documents, remote wipe; shared suites with separate logins and storage per firm), heritage/older buildings along Columbia Street (cabling constraints and landlord rules, planned before quoting), Sapperton/Royal Columbian (referral and results fax flow, linking `/blog/secure-efax-bc-clinics`), and Uptown/Queensborough.
  - "New Westminster law offices" and "New Westminster clinics" subsections under the healthcare/legal list, linking `/blog/law-firm-backup-bc`, `/blog/law-firm-cyber-incident-response-bc` and `/blog/multidisciplinary-clinic-shared-it-bc`; added `/blog/medical-clinic-it-support-cost-bc` to the guides line.
  - Two new FAQs (visible + FAQPage JSON-LD): working securely from the courthouse; IT work in older downtown buildings.
  - Meta/OG description rewritten with local terms (143 chars). TODO owner comment: New Westminster clients that can be mentioned by type.
- Sitemap: bumped lastmod for `/locations/new-westminster`.
- Target keywords: IT support New Westminster, managed IT New Westminster law firm, lawyer IT support New Westminster courthouse, Sapperton clinic IT, Royal Columbian area medical office IT, Columbia Street office network.
- Next steps: same treatment for Surrey (Surrey Memorial area, City Centre/Newton/Cloverdale) and Vancouver (Broadway corridor medical buildings near VGH); once #99 merges, link the medical-clinic cost post from `/industries/medical-clinics`; once #84/#101/#109 merge, cross-link law-firm posts; owner to resolve TODOs.

## 2026-12-02
- Audit: 0 errors at start (36 warnings, all on pages owned by other routines or older non-vertical pages); 0 errors at end (36 warnings, 98 pages).
- Checked open PRs first (#84, #99, #101, #109 and the home-support PRs); none touch `locations/surrey.html`, and the other routines' logs show no Surrey edits. Followed the 2026-12-01 next step.
- Deepened `/locations/surrey` (it was the shared location template with almost no local content). Added:
  - "IT across Surrey's town centres", with subsections on City Centre / Surrey Memorial and the Jim Pattison Outpatient Care and Surgery Centre (referral/results fax flow, linking `/blog/secure-efax-bc-clinics`; new medical buildings near SkyTrain: provider availability, landlord rules, own firewall/Wi-Fi, cellular backup); Newton and the Surrey Provincial Court (working from court, shared suites); real estate and conveyancing practices (payment-redirection/wire fraud defences, linking `/blog/law-firm-email-security-bc`); multilingual front desks (personal messaging apps, practice-controlled channels, phishing in other languages); Cloverdale/Fleetwood/Guildford/South Surrey street-front practices; Campbell Heights/Port Kells/industrial Newton.
  - "Surrey clinics" and "Surrey law offices" subsections, linking `/blog/multidisciplinary-clinic-shared-it-bc`, `/blog/emr-backup-best-practices-bc-clinics`, `/blog/law-firm-backup-bc`, `/blog/law-firm-cyber-incident-response-bc` and `/blog/clio-law-society-bc-security`; guides line now includes the medical-clinic and law-firm cost posts.
  - Two new FAQs (visible + FAQPage JSON-LD): stopping wire fraud on real estate closings; when to involve IT in a City Centre medical-building move.
  - Meta/OG description rewritten with local terms (150 chars). TODO owner comment: Surrey clients that can be mentioned by type.
- Sitemap: bumped lastmod for `/locations/surrey`.
- Target keywords: IT support Surrey, managed IT Surrey clinic, Surrey Memorial area medical office IT, Newton law firm IT support, conveyancing wire fraud Surrey, Campbell Heights warehouse network, Cloverdale dental office IT.
- Next steps: same treatment for Vancouver (Broadway corridor medical buildings near VGH, downtown law towers) and Langley (Langley Memorial area, Willowbrook, Walnut Grove); once #99 merges, link the medical-clinic cost post from `/industries/medical-clinics`; once #84/#101/#109 merge, cross-link law-firm posts; owner to resolve TODOs.

## 2026-12-03
- Audit: 0 errors at start (36 warnings, all on pages owned by other routines or older non-vertical pages); 0 errors at end (36 warnings, 99 pages).
- Checked open PRs first (#84, #99, #101, #109 and the home-support PRs); none touch `locations/vancouver.html`, and the other routines' logs show no Vancouver page edits. Followed the 2026-12-02 next step.
- Deepened `/locations/vancouver` (it had owner-confirmed pricing and the industry list but no local content). Added:
  - "IT across Vancouver's medical and legal districts", with subsections on the Broadway corridor/VGH area (older medical-dental buildings and telecom closets, referral/results fax flow linking `/blog/secure-efax-bc-clinics`, keeping clinic accounts separate from health-authority hospital systems, sessional specialist offices linking `/blog/multidisciplinary-clinic-shared-it-bc`, cellular backup and UPS during Broadway construction); the West End/St. Paul's (planning IT before a move as the new St. Paul's is built on the False Creek Flats); downtown law offices (shared executive suites near the Law Courts treated as untrusted networks, working from the Law Courts/Robson Square/Provincial Court on Main, payment-redirection fraud linking `/blog/law-firm-email-security-bc`, tower contractor logistics); neighbourhood practices in mixed-use buildings (Kitsilano, Kerrisdale, Dunbar, Mount Pleasant, Main, Commercial Drive, Marpole); staff commuting from across the region (linking `/blog/counsellor-home-office-security-bc`).
  - "Vancouver clinics" and "Vancouver law offices" subsections, linking `/blog/emr-backup-best-practices-bc-clinics`, `/blog/clinic-cyber-incident-response-bc`, `/blog/medical-clinic-it-support-cost-bc`, `/blog/it-requirements-new-law-firm-bc`, `/blog/law-firm-backup-bc` and `/blog/law-firm-cyber-incident-response-bc`.
  - "Who we work with" made more specific. Two new FAQs (visible + FAQPage JSON-LD): supporting specialists who also work at VGH/St. Paul's; whether shared downtown suite Wi-Fi is safe.
  - Meta/OG description rewritten with local terms (153 chars). TODO owner comment: confirm the 5–50 staff range and Vancouver clients that can be mentioned by type.
- Sitemap: bumped lastmod for `/locations/vancouver`.
- Target keywords: IT support Vancouver, managed IT Vancouver clinic, Broadway medical office IT, specialist clinic IT Vancouver, downtown Vancouver law firm IT support, West End clinic IT, Kitsilano dental office IT.
- Next steps: same treatment for Langley (Langley Memorial area, Willowbrook, Walnut Grove) and North Vancouver (Lions Gate Hospital area, Lonsdale); consider a Richmond page only with genuinely local content; once #99 merges, link the medical-clinic cost post from `/industries/medical-clinics`; once #84/#101/#109 merge, cross-link law-firm posts; owner to resolve TODOs.

## 2026-12-04
- Audit: 0 errors at start (36 warnings, all on pages owned by other routines or older non-vertical pages); 0 errors at end (36 warnings, 100 pages).
- Checked open PRs first (#84, #99, #101, #109 and the home-support PRs); none touch `locations/langley.html`, and the other routines' logs show no Langley edits. Followed the 2026-12-03 next step.
- Deepened `/locations/langley` (it had owner-confirmed pricing and the industry list but no local content). Added:
  - "IT across the City and Township of Langley", with subsections on Langley Memorial / the City centre (referral and results fax flow linking `/blog/secure-efax-bc-clinics`, keeping clinic accounts separate from health-authority systems, cellular backup and UPS during SkyTrain extension construction on Fraser Highway, involving IT before a lease); Willowbrook, Walnut Grove and Willoughby plaza clinics (retail units not built for clinics, cabling to operatories, shared airwaves, linking `/blog/dental-imaging-backup-bc`; new construction in Willoughby); Fort Langley and Aldergrove; rural Township practices and mobile/large-animal vets (travelling laptops, weak coverage, rural home-office internet, linking `/blog/counsellor-home-office-security-bc`); Gloucester and industrial areas.
  - "Langley clinics" and "Langley law offices" subsections, linking `/blog/emr-backup-best-practices-bc-clinics`, `/blog/clinic-cyber-incident-response-bc`, `/blog/multidisciplinary-clinic-shared-it-bc`, `/blog/physio-clinic-booking-software-security-bc`, `/blog/law-firm-email-security-bc`, `/blog/law-firm-backup-bc` and `/blog/it-requirements-new-law-firm-bc`; guides line now includes the medical-clinic cost post.
  - "Who we work with" made more specific (adds clinics, vets, law offices, notaries). Two new FAQs (visible + FAQPage JSON-LD): SkyTrain construction outages; supporting a mobile/large-animal vet practice.
  - Meta/OG description rewritten with local terms (153 chars). TODO owner comment: Langley clients that can be mentioned by type; confirm notaries as a named client type.
- Sitemap: bumped lastmod for `/locations/langley`.
- Target keywords: IT support Langley, managed IT Langley clinic, Langley Memorial area medical office IT, Willowbrook dental office IT, Walnut Grove clinic IT support, Langley law firm IT, mobile veterinarian IT Langley, Aldergrove IT support.
- Next steps: same treatment for North Vancouver (Lions Gate Hospital area, Lonsdale, North Shore law offices) and Chilliwack/Mission; consider a Richmond or Coquitlam page only with genuinely local content; once #99 merges, link the medical-clinic cost post from `/industries/medical-clinics`; once #84/#101/#109 merge, cross-link law-firm posts; owner to resolve TODOs.

## 2026-12-05
- Audit: 0 errors at start (36 warnings, all on pages owned by other routines or older non-vertical pages); 0 errors at end (36 warnings, 100 pages).
- Checked open PRs first (#84, #99, #101, #109, #125 and the home-support PRs); none touch `locations/north-vancouver.html`, and the other routines' logs show no North Vancouver edits. Followed the 2026-12-04 next step (PR #125, Langley).
- Deepened `/locations/north-vancouver` (it was the shared location template with almost no local content). Added:
  - "IT across the North Shore", with subsections on Central Lonsdale/Lions Gate Hospital (referral/results fax flow linking `/blog/secure-efax-bc-clinics`; keeping clinic accounts separate from Vancouver Coastal Health hospital systems); Lower Lonsdale/the Quay/Shipyards (checking provider reach and building rules before a lease, own firewall/Wi-Fi, SeaBus and hybrid staff); North Shore law offices (Lonsdale, courthouse on East 23rd, Ambleside/Dundarave: MFA, encrypted laptops with remote wipe, separate backups, home-office rules, payment-redirection fraud linking `/blog/law-firm-email-security-bc`); bridges, hills and winter storms (remote-first support, UPS, cellular backup, laptops, call forwarding, off-site tested backups); village practices in Lynn Valley, Edgemont, Deep Cove and Marine Drive (network segmentation, imaging equipment).
  - "North Vancouver clinics" and "North Shore law offices" subsections linking `/blog/emr-backup-best-practices-bc-clinics`, `/blog/clinic-cyber-incident-response-bc`, `/blog/multidisciplinary-clinic-shared-it-bc`, `/blog/counsellor-home-office-security-bc`, `/blog/medical-clinic-it-support-cost-bc`, `/blog/it-requirements-new-law-firm-bc`, `/blog/law-firm-backup-bc` and `/blog/law-firm-cyber-incident-response-bc`.
  - "Who we work with" made more specific. Two new FAQs (visible + FAQPage JSON-LD): what happens when a bridge closure or snow stops an onsite visit; keeping a clinic running through a windstorm power outage.
  - Meta/OG description rewritten with local terms (153 chars). TODO owner comment: North/West Vancouver clients that can be mentioned by type.
- Sitemap: bumped lastmod for `/locations/north-vancouver` (line is not adjacent to the Langley line changed in #125, so no conflict expected).
- Target keywords: IT support North Vancouver, managed IT North Vancouver clinic, Lonsdale medical office IT, Lions Gate Hospital area clinic IT, North Shore law firm IT support, West Vancouver lawyer IT, Lynn Valley dental office IT, power outage backup clinic North Shore.
- Next steps: same treatment for Chilliwack and Mission (Chilliwack General Hospital area, Chilliwack Law Courts; Mission Memorial area), or a dedicated West Vancouver page only if it can carry genuinely distinct content; consider a Richmond or Coquitlam page on the same terms; once #99 merges, link the medical-clinic cost post from `/industries/medical-clinics`; once #84/#101/#109 merge, cross-link law-firm posts; owner to resolve TODOs and review the backlog of open daily PRs.

## 2026-12-06
- Audit: 0 errors at start (36 warnings, all on pages owned by other routines or older non-vertical pages); 0 errors at end (36 warnings, 101 pages).
- Checked open PRs first (#84, #99, #101, #109, #125 and the home-support PRs); none touch `locations/chilliwack.html`, and the other routines' logs show no Chilliwack edits. Followed the 2026-12-05 next step.
- Deepened `/locations/chilliwack` (it was the shared location template with almost no local content). Added:
  - "IT across Chilliwack, from downtown to Vedder", with subsections on Chilliwack General Hospital-area medical offices (referral/results fax flow linking `/blog/secure-efax-bc-clinics`; keeping clinic accounts separate from Fraser Health systems; locums, multi-site physicians and virtual visits, linking `/blog/medical-clinic-it-support-cost-bc`); downtown law offices near the Law Courts (MFA, encrypted laptops, hotspot at court, payment-redirection fraud on new-build closings linking `/blog/law-firm-email-security-bc`, separate backups linking `/blog/law-firm-backup-bc`, older Wellington/Yale buildings); Sardis/Vedder/Garrison Crossing plaza clinics (segmentation, named front-desk logins, imaging backups linking the dental and optometry imaging backup posts); farm-country veterinary and rural practices in Rosedale, Yarrow, Greendale and toward Agassiz (rural internet and backup connection, offline-capable devices for farm calls, single-PC imaging equipment, bandwidth-aware backups, linking `/industries/veterinary` and the vet cost post); floods and Highway 1 closures (Nov 2021 as context; tested off-site backups, nothing on the floor, UPS, remote work, call forwarding).
  - "Chilliwack clinics" and "Chilliwack law offices" subsections linking EMR backup, clinic incident response, multidisciplinary clinic, medical/dental cost, new-law-firm, law-firm backup, incident response and cost posts.
  - "Who we work with" made more specific. Two new FAQs (visible + FAQPage JSON-LD): Highway 1 closures; rural/vet practices in Rosedale, Yarrow or Agassiz.
  - Meta/OG description rewritten with local terms (147 chars). TODO owner comment: Chilliwack clients by type; confirm the existing 20–25 minute drive time.
- Sitemap: bumped lastmod for `/locations/chilliwack`. Note: this line sits next to the Langley line changed in #125, so whichever merges second may need a trivial sitemap conflict resolved (keep both dates).
- Target keywords: IT support Chilliwack, managed IT Chilliwack clinic, Chilliwack General Hospital area medical office IT, Chilliwack law firm IT support, Sardis dental office IT, Chilliwack veterinary clinic IT, rural internet backup Fraser Valley, flood-ready backups Chilliwack.
- Next steps: same treatment for Mission (Mission Memorial area, downtown/First Avenue, Hatzic and rural sites) and Maple Ridge/Pitt Meadows; consider a Richmond or Coquitlam page only with genuinely local content; once #99 merges, link the medical-clinic cost post from `/industries/medical-clinics`; once #84/#101/#109 merge, cross-link law-firm posts; owner to resolve TODOs and review the backlog of open daily PRs.

## 2026-12-07
- Audit: 0 errors at start (36 warnings, all on pages owned by other routines or older non-vertical pages); 0 errors at end (36 warnings, 101 pages).
- Checked open PRs first (#84, #99, #101, #109, #125, #129 and the home-support PRs); none touch `locations/mission.html`, and the other routines' logs show no Mission edits. Followed the 2026-12-06 next step (PR #129, Chilliwack).
- Deepened `/locations/mission` (it was the shared location template with almost no local content). Added:
  - "IT across Mission, from downtown to Hatzic and Stave Falls", with subsections on Mission Memorial Hospital-area medical offices (referral/results fax flow linking `/blog/secure-efax-bc-clinics`; keeping clinic accounts separate from Fraser Health systems); downtown/First Avenue offices in older buildings (cabling, single provider, shared closets, own firewall/Wi-Fi); law offices (real estate closings in Cedar Valley/Silverdale and payment-redirection fraud linking `/blog/law-firm-email-security-bc`; secure laptops for court days elsewhere in the valley); rural practices in Hatzic, Dewdney, Stave Falls and Steelhead (limited providers, cellular backup, backup scheduling, offline devices for farm-call vets linking `/industries/veterinary`); commuting staff and the West Coast Express (managed laptops, linking `/blog/counsellor-home-office-security-bc`); floods, windstorms and the Mission Bridge (tested off-site backups, UPS, call forwarding).
  - "Mission clinics" and "Mission law offices" subsections linking the multidisciplinary clinic, clinic incident response, new-law-firm, law-firm backup and law-firm incident response posts; guides line now includes the medical-clinic and dental cost posts.
  - "Who we work with" made more specific. Two new FAQs (visible + FAQPage JSON-LD): cloud backups on slow rural internet past Hatzic; stopping real estate wire fraud.
  - Meta/OG description rewritten with local terms (144 chars). TODO owner comment: Mission clients by type; confirm the existing 20-minute drive time.
- Sitemap: bumped lastmod for `/locations/mission`.
- Target keywords: IT support Mission BC, managed IT Mission clinic, Mission Memorial Hospital area medical office IT, Mission law firm IT support, real estate wire fraud Mission, Hatzic rural internet backup, Mission veterinary clinic IT.
- Next steps: same treatment for Maple Ridge (Ridge Meadows Hospital area, Haney town centre, Pitt Meadows); consider a Richmond or Coquitlam page only with genuinely local content; once #99 merges, link the medical-clinic cost post from `/industries/medical-clinics`; once #84/#101/#109 merge, cross-link law-firm posts; owner to resolve TODOs and review the backlog of open daily PRs (now #84, #99, #101, #109, #125, #129 and this one).

## 2026-12-08
- Audit: 0 errors at start (36 warnings, all on pages owned by other routines or older non-vertical pages); 0 errors at end (36 warnings, 101 pages).
- Checked open PRs first (#84, #99, #101, #109, #125, #129, #131 and the home-support PRs); none touch `locations/maple-ridge.html`, and the other routines' logs show no Maple Ridge edits. Followed the 2026-12-07 next step (PR #131, Mission).
- Deepened `/locations/maple-ridge` (it was the shared location template with almost no local content). Added:
  - "IT across Maple Ridge and Pitt Meadows", with subsections on the Ridge Meadows Hospital area (referral/results fax flow linking `/blog/secure-efax-bc-clinics`; keeping clinic accounts separate from Fraser Health systems); the Haney town centre (older buildings on 224th Street, Dewdney Trunk Road and Lougheed Highway vs. strata rules in newer condo podiums; own firewall/Wi-Fi); new clinics in Albion, Silver Valley and Cottonwood (a checklist: order internet early, plan cabling with the contractor, separate networks, test before opening day); law offices (real estate payment-redirection fraud linking `/blog/law-firm-email-security-bc`; encrypted laptops for court travel); Pitt Meadows business parks, farms and rural Maple Ridge (cellular backup, backup scheduling, offline laptops for farm-call vets linking `/industries/veterinary`); bridges, commuters and the Fraser River (managed home-office laptops linking `/blog/counsellor-home-office-security-bc`, UPS, cellular backup, call forwarding, tested off-site backups).
  - "Maple Ridge clinics" and "Maple Ridge and Pitt Meadows law offices" subsections linking the EMR backup, clinic incident response, multidisciplinary clinic, medical-clinic cost, new-law-firm, law-firm backup and law-firm incident response posts; guides line now includes the law-firm cost post.
  - "Who we work with" made more specific. Two new FAQs (visible + FAQPage JSON-LD): when to involve IT when opening a clinic in Albion/Silver Valley; supporting a practice with offices in both Maple Ridge and Pitt Meadows.
  - Meta/OG description rewritten with local terms (145 chars). TODO owner comment: Maple Ridge/Pitt Meadows clients by type; confirm the existing 40–45 minute drive time.
- Sitemap: bumped lastmod for `/locations/maple-ridge`. Note: this line is directly below the Mission line changed in #131, so merging both may produce a trivial conflict; keep both new dates.
- Target keywords: IT support Maple Ridge, managed IT Maple Ridge clinic, Ridge Meadows Hospital area medical office IT, Pitt Meadows IT support, new dental clinic IT setup Silver Valley, Maple Ridge law firm IT support, real estate wire fraud Maple Ridge.
- Next steps: all existing location pages except Abbotsford and Whistler now have local content (pending merges); next, deepen `/locations/abbotsford` (home base: Abbotsford Regional Hospital area, Abbotsford Law Courts, farm and industrial practices) or consider a Richmond or Coquitlam page only with genuinely local content; once #99 merges, link the medical-clinic cost post from `/industries/medical-clinics`; once #84/#101/#109 merge, cross-link law-firm posts; owner to resolve TODOs and review the backlog of open daily PRs (now #84, #99, #101, #109, #125, #129, #131 and this one).

## 2026-12-09
- Audit: 0 errors at start (35 warnings, all on pages owned by other routines or older non-vertical pages); 0 errors at end (35 warnings, 102 pages).
- Checked open PRs first (#84, #99, #101, #109, #125, #129, #131 and the home-support PRs); none touch `locations/abbotsford.html`, and the other routines' logs show no Abbotsford page edits. Followed the 2026-12-08 next step.
- Deepened `/locations/abbotsford` (home base; it had pricing and the industry list but no local content). Added:
  - "IT across Abbotsford, from the hospital to Sumas Prairie", with subsections on the Abbotsford Regional Hospital and Cancer Centre area (referral/results fax flow linking `/blog/secure-efax-bc-clinics`; keeping clinic accounts separate from Fraser Health systems); law offices near the Abbotsford Law Courts on South Fraser Way (real estate payment-redirection fraud linking `/blog/law-firm-email-security-bc`, working from court, shared suites); Clearbrook/Sevenoaks/South Fraser Way strip-mall and medical-building units (inherited wiring, own firewall/Wi-Fi, network segmentation for imaging); historic downtown older buildings; Sumas Prairie, Matsqui, Bradner and Mount Lehman farms and vets (cellular backup, offline laptops, linking `/industries/veterinary`) and continuity planning after the November 2021 floods and highway closures; UFV students and co-op placements (account onboarding/offboarding).
  - "Abbotsford clinics" and "Abbotsford law offices" subsections linking the EMR backup, clinic incident response, multidisciplinary clinic, medical-clinic cost, new-law-firm, law-firm backup and law-firm incident response posts; guides line now includes the allied-health cost and dental imaging backup posts.
  - "Who we work with" made more specific. Two new FAQs (visible + FAQPage JSON-LD): planning for another flood or highway closure; supporting physicians who also work at Abbotsford Regional Hospital.
  - Meta/OG description rewritten with local terms (144 chars). TODO owner comment: Abbotsford clients that can be mentioned by type.
- Sitemap: bumped lastmod for `/locations/abbotsford`. This line is directly above the Chilliwack line changed in #129, so merging both may produce a trivial conflict; keep both new dates.
- Target keywords: IT support Abbotsford, managed IT Abbotsford clinic, Abbotsford Regional Hospital area medical office IT, Abbotsford law firm IT support, Clearbrook dental office IT, Sumas Prairie veterinary IT, flood business continuity Abbotsford.
- Next steps: all location pages except Whistler now have local content (pending merges). Next, switch back to vertical work: deepen `/industries/law-firms` or `/industries/dental` once the backlog of law-firm PRs (#84/#101/#109) merges, or write a new in-depth post (e.g. "Naturopath clinic IT and practice software security in BC" or "PCLaw/LEAP vs Clio: moving a BC firm's practice management to the cloud safely"); consider a Richmond or Coquitlam page only with genuinely local content; owner to resolve TODOs and review the open daily PRs.

## 2026-12-11
- Audit: 0 errors at start (33 warnings, all on pages owned by other routines or older non-vertical pages); 0 errors at end (33 warnings, 118 pages including the new post).
- Checked open PRs first (#139 veterinary guide, #140 and #138 home support, #3 home support). None touch the law-firm pages or blog index, so no conflicts expected. The 2026-12-09 log suggested switching back to vertical work, so this run covers the law-firm side.
- Wrote one new in-depth post: `/blog/trust-accounting-security-bc-law-firms` (about 1,450 words of article body). It covers trust records and access (named logins, least privilege, separation of duties and the sole-practitioner review), MFA and bank alerts, audit trails, payment redirection on trust disbursements, off-site ledger copies and restore tests, staff departures and record retention, devices and remote work, common mistakes, a monthly check, and four FAQs (visible + FAQPage JSON-LD). It stays general: no Law Society rule numbers or retention periods are stated; they are left as TODO owner comments.
- Added the post to `blog/index.html` (Published list and BlogPosting JSON-LD), to `sitemap.xml`, and linked it from the guides paragraph on `/industries/law-firms`.
- Owner-confirmed facts used exactly: $95 per user per month, minimum 5 users, 1-year agreement; M365, after-hours and on-site billed separately; on-site free if not fixable remotely; free assessment within 300 km of Abbotsford or remote.
- Target keywords: trust accounting security BC law firm, trust account fraud BC lawyer, law firm trust ledger backup, Law Society trust records IT, trust account audit trail.
- Next steps: deepen `/industries/dental` (still the thinnest vertical page with no dedicated FAQ on imaging and privacy), then a naturopath/massage/psychologist angle on `/industries/allied-health`; once #84/#101/#109 merge, cross-link the law-firm posts; owner to confirm the trust-record retention period and the Law Society guidance link flagged by TODO in this post, and to resolve the other TODOs on the location pages.

## 2026-12-14
- Audit: 0 errors at start (31 warnings, lastmod-vs-commit and home-support/other-routine pages); 0 errors at end (31 warnings, 119 pages).
- Checked the log first: last run (12-11) suggested deepening `/industries/dental`. That page already had a service block, imaging section, cost line and seven FAQs, so this run added the missing "what to ask an IT provider" guidance rather than repeating the basics.
- Changes to `/industries/dental`:
  - New section "Questions to ask any IT provider about your dental office" (`#ask-provider`): vendor experience, where X-rays/pans/CBCT are stored and backed up, per-person logins and offboarding, what the monthly price includes (owner-confirmed: M365, after-hours and on-site billed separately; on-site free if not fixable remotely), behaviour during an internet outage, and restore tests. Links the free IT assessment.
  - Tightened the assessment FAQ wording, which repeated "free" in both the visible answer and the FAQPage JSON-LD (the two texts still match).
- Sitemap: bumped lastmod for `/industries/dental`.
- Target keywords: IT provider dental office questions, dental office IT provider BC, Dentrix/Eaglesoft IT support, CBCT backup dental, dental practice IT support Abbotsford.
- Not changed: no new claims, prices or case studies were added. The dental page's privacy answer still refers to PIPA and the College of Dental Surgeons of BC, and the owner TODOs remain.
- Next steps: deepen `/industries/allied-health` with naturopath, massage and psychology angles (or a short section on each practice type), using only facts already on the site; then the still-pending `/industries/physiotherapy` or `/industries/veterinary` depth check; once the open law-firm PRs merge, cross-link the trust-accounting post from the new law-firm location text; owner to confirm the TODOs on the dental page (software experience, part-time staff pricing, storage planning).

## 2026-12-15
- Audit: 0 errors at start (31 warnings); 0 errors at end (29 warnings, 120 pages checked).
- Followed the 2026-12-14 next step: deepened `/industries/allied-health` with a "Notes by practice type" section (physiotherapy, chiropractic and massage, naturopathy, counselling and psychology), each linking to an existing page. Added one FAQ (naturopathic clinics that sell products: visible + FAQPage JSON-LD). Facts used are general practical advice plus facts already on the site; no clients, stats, prices or product partnerships. TODO owner comment: confirm naturopathic clinics that sell products are a current client type and whether card terminal set-up is in scope.
- Owner-requested pricing line was missing from the industry pages even though the 2026-10-13 log says it was added. Added "Custom billing is available for fewer than 5 users." to the pricing paragraph and pricing FAQ (visible + JSON-LD) on `/industries/allied-health`, `chiropractic`, `counselling`, `dental`, `law-firms`, `medical-clinics`, `optometry` and `veterinary`. Wording matches `services.html` and `free-it-assessment.html`.
- Sitemap: bumped lastmod for the eight industry pages above.
- Target keywords: IT support naturopathic clinic BC, IT support massage clinic Lower Mainland, counselling practice IT security BC, physiotherapy clinic IT support Abbotsford.
- Not changed: blog posts still state the $95 price without the custom-billing line; they were outside the owner's list for this fix. Left for a later run or owner decision.
- Next steps: `/industries/physiotherapy` only if it can be distinct from allied-health (e.g. physio-specific booking and exercise-program workflows, already partly covered by the physio booking post); add the custom-billing line to the cost blog posts if the owner wants it there too; owner to resolve the naturopathy TODO and the open TODOs on dental and law-firms.

## 2026-12-16
- Audit: 0 errors at start (124 warnings); 0 errors at end (123 warnings, 126 pages checked).
- Checked the log first. The 2026-12-15 entry said `/industries/physiotherapy` only if it could be distinct from allied-health. It is: there was no physiotherapy landing page, and physio has its own workflows (treatment-room tablets, exercise programs and handouts sent to patients, ICBC and WorkSafeBC claim paperwork, front-desk card payments, shared rooms with other practitioners, home visits). Built it as a new vertical page.
- New page `/industries/physiotherapy` (about 1,300 words of body text): intro and what a physio clinic depends on (booking and charting access, treatment-room lock-outs, exercise-program sharing, claim paperwork, shared rooms, card terminals, backups, ransomware readiness), a section on clinicians who work away from the clinic, downtime planning, costs and how we work, seven FAQs (visible + FAQPage JSON-LD), service-area links, and a CTA. Owner-confirmed pricing and assessment wording used exactly, including the custom billing line for fewer than 5 users. No clients, statistics, or regulator-specific rules stated; the page refers to the regulatory college and counsel, as the allied-health page does. One TODO owner comment: whether any physio clients can be described by type.
- Linked from `/industries` (hub button list), from `/industries/allied-health` (physio practice note and service-area list), and in `sitemap.xml` (new entry, lastmod 2026-12-16). Bumped the stale lastmod on `/blog/allied-health-clinic-it-support-cost-bc` (it was older than its last change, which cleared one audit warning).
- `scripts/seo_audit.py`: 0 errors, 123 warnings (no warnings on the new page).
- Target keywords: physiotherapy clinic IT support BC, IT support for physio clinic Lower Mainland, physio clinic IT Abbotsford, ICBC WorkSafeBC claim paperwork security, physio clinic exercise program security, treatment room tablet lock physiotherapy.
- Not changed: the physio booking post and the allied-health cost post still say the $95 price without the custom-billing line on every line; the 2026-12-15 entry left that for a later decision.
- Next steps: add a short "Physiotherapy" cross-link from the physio booking post to the new page; `/industries/veterinary` depth check (its FAQ and cost post links); a naturopath- or massage-specific blog post only if it can carry facts already on the site; owner to confirm the physio TODO and the open TODOs on allied-health (naturopathy) and dental.

## 2026-12-17
- Audit: 0 errors at start (124 warnings, lastmod-vs-commit and home-support/other-routine pages); 0 errors at end (121 warnings, 128 pages checked, no warnings on the new post).
- Checked the log and open PRs first. PR #139 (`seo/daily-2026-12-10`) edits `/industries/veterinary`, so this run did not touch that page and left the vet depth check for after #139 merges. The 2026-12-16 next step (physio cross-link from the physio booking post) was done in the same run.
- New post `/blog/new-clinic-it-setup-checklist-bc` (about 1,700 words of body text, 10 sections plus a short checklist): privacy obligations first, practice-software vendor questions in writing, accounts and offboarding, email and secure fax, separate clinic, guest and vendor-managed networks, devices and treatment rooms, imaging storage, card terminals, restore-tested backups, incident plan and insurance answers, and who looks after IT. Covers the owner-requested "new clinic setup" keyword group from the 2026-12-15 keyword-map update. Visible CTA to `/free-it-assessment` and the phone line. No clients, statistics, regulator rules or product partnerships stated.
- Owner-confirmed pricing and assessment wording used exactly ($95 per user per month, minimum 5 users, 1-year agreement, M365 / after-hours / on-site billed separately, on-site free if not fixable remotely, custom billing for fewer than 5 users, free assessment within 300 km of Abbotsford or remote).
- Internal links: the new post links to `/industries/medical-clinics`, `/industries/physiotherapy`, `/industries/dental`, `/industries/allied-health` and six existing blog posts. It is listed at the top of `blog/index.html` (Published list and ItemList JSON-LD) and added to `sitemap.xml`.
- `/blog/physio-clinic-booking-software-security-bc`: added links to `/industries/physiotherapy` and the new checklist (the 2026-12-16 next step). Its `lastmod` in the sitemap was not bumped; the audit warning remains.
- Target keywords: new clinic IT setup BC, clinic IT setup checklist BC, IT requirements new medical clinic BC, new physio clinic IT setup, opening a dental office IT checklist BC.
- Not changed: the $95 price line on the cost posts (custom-billing line still not added there, per the 2026-12-15 decision); no change to `/industries/veterinary` while PR #139 is open.
- TODO owner (in the post): whether new-clinic setup is a separate fixed-scope project with its own pricing and whether it can be described on the site.
- Next steps: after #139 merges, do the `/industries/veterinary` depth check (add a "Questions to ask any IT provider" section like the dental page, and tighten the repeated "free" in the assessment FAQ); a matching "new office setup" checklist for the owner-requested office keyword group (keep it distinct from the law-firm IT requirements post); cross-link the new clinic post from `/industries/medical-clinics` once the owner confirms the TODO.

## 2026-12-18
- Audit: 0 errors at start (124 warnings); 0 errors at end (122 warnings, 128 pages checked).
- Checked the log and open PRs first. PR #139 (`/industries/veterinary`, the vet depth check) is still open, so that page was not touched. The 12-17 entry also suggested a "new office setup" checklist and a medical-clinics link to the new-clinic post; the latter waits for the owner to confirm the TODO on that post. This run did the law-firm version of the "questions to ask an IT provider" section, which the dental page got on 12-14 and the law-firm page never had.
- Changes to `/industries/law-firms`:
  - New section "Questions to ask any IT provider about your law firm" (`#ask-provider`), placed before "How we work with firms". Seven questions: experience with Clio, PCLaw, Actionstep and LEAP (and vendor coordination); where client data is stored and who can access it; named logins, least privilege and phone call-backs for trust-account payments; what the monthly price includes (owner-confirmed wording, custom billing for fewer than 5 users); how urgent filing or court-day problems are handled; a real restore test of one matter or accounting set; and what happens to files, mailboxes and exports when the agreement ends.
  - Written as questions, with no new prices, response times, statistics or Law Society rule references. The cloud-due-diligence sentence refers the reader to the Law Society's guidance rather than stating what it requires.
- Sitemap: bumped lastmod for `/industries/law-firms`.
- Target keywords: IT provider law firm questions BC, questions to ask IT company law firm, Clio PCLaw LEAP IT support, law firm IT contract exit data, law firm IT support Lower Mainland.
- Not changed: no FAQ added, so the FAQPage JSON-LD still matches the visible FAQ answers; `/industries/veterinary` waits for #139.
- TODO owner (none new): response times for urgent or after-hours problems on court days are not stated on the site. The new question asks the reader to raise this; the owner should confirm what can be promised before it is added to the page.
- Next steps: after #139 merges, do the `/industries/veterinary` depth check (add the same "questions to ask" section, and tighten the repeated "free" in the assessment FAQ). Once the owner confirms the TODO on the new clinic checklist, link it from `/industries/medical-clinics`. A "new office setup" checklist for the office keyword group should stay distinct from the law-firm IT requirements post.

## 2026-12-19
- Audit: 0 errors at start (128 pages, 119 warnings); 0 errors at end (129 pages, 119 warnings, no new warnings on the new post).
- Checked the log and open PRs first. PR #139 (`/industries/veterinary` depth check) is still open, so that page was not touched. PR #143 (naturopath and massage set-up guide) and PR #145 (retiring an old law firm server) are open, so this run avoided both topics.
- Gap check: every industry page is already 1,600+ words, and cost guidance for chiropractic and massage sits in the allied-health cost post, so a separate chiro post would duplicate it. No existing post covers moving practice software (EMR, Clio, PCLaw and similar) without losing records. That became this run's item.
- New post `/blog/switching-practice-software-bc` (about 1,600 words of body text): what must survive the move, inventorying data that nobody lists (attachments, custom fields, audit history), contract and export checks before cancelling, protecting temporary export copies, testing on a copy with counts, samples and trust or billing reconciliation, cutover with a rollback plan, archiving the old system against retention obligations, staff training and offboarding, who does which part, and a list of questions to answer before signing. Written for clinics and small law firms. Regulator and Law Society obligations are referred to, not restated.
- Owner-confirmed pricing and assessment wording used exactly ($95 per user per month, minimum 5 users, 1-year agreement, delivered remotely during business hours, Microsoft 365 / after-hours / on-site billed separately, on-site free if not fixable remotely, custom billing for fewer than 5 users, free assessment within 300 km of Abbotsford or remote). The visible CTA is "Book a free IT assessment" plus the phone line.
- TODO owner (in the post): whether a practice-software migration is offered as a separately scoped project, how it would be priced, and whether it can be described on the site. No migration price is stated.
- Internal links: new post links to `/blog/clio-law-society-bc-security`, `/blog/emr-backup-best-practices-bc-clinics`, `/blog/new-clinic-it-setup-checklist-bc`, `/free-it-assessment`. Linked from `/industries/medical-clinics` (EMR bullet) and `/industries/law-firms` (cost paragraph). Listed at the top of `blog/index.html` (Published list and BlogPosting JSON-LD) and added to `sitemap.xml`.
- Target keywords: switching EMR without losing records BC, EMR migration clinic BC, moving law firm practice software BC, Clio migration Law Society BC, PCLaw data migration, practice software export and reconciliation.
- Not changed: `/industries/veterinary` (waiting on #139); no FAQ added to any industry page, so their FAQPage JSON-LD still matches their visible FAQs; no change to the $95 price lines on the cost posts.
- Next steps: after #139 merges, do the `/industries/veterinary` depth check (add a "Questions to ask any IT provider" section, and tighten the repeated "free" in the assessment FAQ). Once the owner answers the migration TODO, decide whether to add a migration line to `/industries/medical-clinics` and `/industries/law-firms`. Owner to confirm the new-clinic TODO, then link that checklist from `/industries/medical-clinics`. After #145 merges, check that the server-retirement post and this migration post cross-link rather than repeat the decommissioning steps.
