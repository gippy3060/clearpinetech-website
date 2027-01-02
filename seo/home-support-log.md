# Home support SEO log

Separate from the business/MSP SEO work. Scope: `/home-support/` URLs only.

## 2026-10-07
- Built the hub `/home-support/` ("Remote Tech Support for Home Users Across Canada, $100 flat"): above-the-fold call CTA, brand disclaimer (top and bottom), permission/end-session statement, how-it-works, FAQ, Service + Offer ($100 CAD, areaServed Canada) + FAQPage + Breadcrumb JSON-LD.
- Added "Home tech support" link to the footer of every page, plus a pointer on `services.html`, and the hub URL in `sitemap.xml`.
- Note: `scripts/seo_audit.py` does not exist on `main`, so the audit could not be run; checked links/JSON-LD manually.
- Open owner question (TODO comment in hub): what happens if a problem cannot be fixed remotely; which remote tool is used.
- Target keywords: remote tech support Canada, online computer help, home tech support Canada.

### Next steps
1. `/home-support/printer-help` (then `printer-help/hp`, brother, canon)
2. `/home-support/wifi-router-help` and `wifi-extender-setup`
3. `/home-support/computer-help`, `virus-removal`, `software-help`
4. Blog: "Why does my printer say offline?", "How to fix weak Wi-Fi in a Canadian home"
5. Link each child from the hub cards (cards currently anchor to the hub sections).

## 2026-10-08
- Added `/home-support/printer-help/`: above-the-fold call CTA, brand disclaimer (top and bottom), permission/end-session statement, problem cards, a real "printer offline" Windows/Mac self-help checklist, limits of remote support, FAQ, Service + Offer ($100 CAD, areaServed Canada) + HowTo + FAQPage + Breadcrumb JSON-LD.
- Linked it from the hub printer card and the footer "Printer help" link on hub and new page; added to `sitemap.xml`.
- `scripts/seo_audit.py`: 0 errors (warnings pre-exist on other pages).
- Owner confirmed 2026-10-08: no charge if the problem cannot be fixed. Added to printer page and hub; TODO removed (hub still has a TODO on which remote tool is used).
- Target keywords: printer help Canada, printer offline fix, wifi printer setup, remote printer support.
- Note: the footer "Printer help" link on other site pages still points to `/home-support/#printer`; update site-wide when convenient.

### Next steps
1. `/home-support/wifi-router-help` and `wifi-extender-setup`
2. `/home-support/computer-help`, `virus-removal`, `software-help`
3. Brand pages: `printer-help/hp`, `brother`, `canon`
4. Blog: "Why does my printer say offline? Fixes for HP, Brother & Canon", "How to fix weak Wi-Fi in a Canadian home"

## 2026-10-09
- Added `/home-support/wifi-router-help/`: above-the-fold call CTA, brand/ISP disclaimer (top and bottom), permission/end-session statement, problem cards, routers-we-work-with cards (Netgear, TP-Link, ASUS, D-Link, Linksys, Eero, Google Nest Wifi, Rogers/Bell/Telus/Shaw/Videotron), self-help checklist for weak Wi-Fi, limits of remote support, FAQ, Service + Offer ($100 CAD, areaServed Canada) + HowTo + FAQPage + Breadcrumb JSON-LD.
- Linked from the hub Wi-Fi card and the "Wi-Fi & router help" footer link (hub, printer page, new page); added to `sitemap.xml`.
- `scripts/seo_audit.py`: 0 errors.
- Target keywords: wifi router help Canada, fix weak wifi, router setup help, mesh wifi setup.
- Note: the footer "Wi-Fi & router help" link on other site pages (outside /home-support/) may still point to `/home-support/#wifi`; update site-wide when convenient.

### Next steps
1. `/home-support/wifi-extender-setup`
2. `/home-support/computer-help`, `virus-removal`, `software-help`
3. Brand pages: `printer-help/hp`, `brother`, `canon`; `wifi-router-help/tp-link`
4. Blog: "Why does my printer say offline? Fixes for HP, Brother & Canon", "How to fix weak Wi-Fi in a Canadian home"

## 2026-10-10
- Converted the hub, `/home-support/printer-help/` and `/home-support/wifi-router-help/` from "Canada" to "Canada and the USA": titles, meta/OG descriptions, H1s, copy, FAQ, Service JSON-LD `areaServed` (Canada + United States) and `hoursAvailable` (Mon–Fri 08:00–20:00).
- Added to each page: hours block (Pacific Time with Mountain/Central/Eastern/Atlantic equivalents), CAD-to-USD card-conversion note, BC phone note for US callers, the "never call/text/email first, no pop-ups, no gift card/wire/crypto" statement, and hours in the bottom CTA.
- Added US ISPs (Xfinity, Comcast, Spectrum, AT&T, Verizon Fios, Cox) to the Wi-Fi page card, FAQ and disclaimers; hub disclaimer now names more brands.
- Footer links: only home-support pages carry the "Printer help"/"Wi-Fi & router help" links and they already point to the real pages; other site pages only link the hub, so no site-wide edit was needed.
- `scripts/seo_audit.py`: 0 errors.
- Target keywords: remote tech support USA/Canada, online computer help, printer help, wifi router help (CA and US).
- Owner confirmed (follow-up): remote tools "any connect and quick assist" (name of first tool unclear), all payment methods accepted, 2 sessions per issue. Added visible text to the three pages; TODO remains for tool name, whether 2 sessions fall under one $100 fee. Payment resolved: all major cards accepted; never gift card, wire or crypto.

### Next steps
1. `/home-support/seniors` (with "How to spot a tech-support scam")
2. `/home-support/computer-help`, `virus-removal`, `email-help`
3. `phone-tablet-help`, `smart-tv-streaming-help`, `wifi-extender-setup`, `smart-home-camera-help`
4. Brand pages: printer-help/hp, computer-help/mac, wifi-router-help/xfinity, spectrum, tp-link, netgear

## 2026-10-11
- Added `/home-support/seniors/` ("Patient Remote Computer Help for Seniors"): large call buttons (new `.btn-lg` rule in `css/styles.css`), plain-language "what to expect" steps, problem cards, family-can-join/book section, "How to spot a tech-support scam" (with CAFC and ReportFraud.ftc.gov reporting), FAQ, safety promises, price/CAD note, hours, BC phone note, brand disclaimer top and bottom, Service + Offer + FAQPage + Breadcrumb JSON-LD.
- Linked from hub intro and the footer of the three home-support pages; added to `sitemap.xml`.
- Target keywords: online tech support for seniors, computer help for seniors (CA and US), tech help for elderly parents.
- Owner confirmed 2026-10-11: remote tools are Quick Assist (Windows) and LogMeIn (Mac); two sessions for the same issue are covered by the one $100 CAD fee. Added to all four pages, TODOs removed.

### Next steps
1. `/home-support/computer-help`, `virus-removal` (incl. scam clean-up), `email-help`
2. `phone-tablet-help`, `smart-tv-streaming-help`, `wifi-extender-setup`, `smart-home-camera-help`
3. Brand pages: printer-help/hp, computer-help/mac, wifi-router-help/xfinity, spectrum, tp-link, netgear
4. Blog: "How to tell if a tech support call is a scam"

## 2026-10-12
- Added `/home-support/computer-help/` ("Remote Computer Help for Windows and Mac"): large call buttons, services cards (slow computer, new computer setup, software, Microsoft 365, backups, antivirus), a real Windows/Mac slow-computer checklist, honest limits of remote support (failed drives need a lab), FAQ, price/CAD note, hours, BC phone note, brand disclaimer top and bottom, Service + Offer + FAQPage + Breadcrumb JSON-LD.
- Linked from the hub computer card; footer "Computer help" link on all home-support pages now points to the real page; added to `sitemap.xml`.
- `scripts/seo_audit.py`: 0 errors.
- Target keywords: remote computer help, slow computer fix, new computer setup help, Microsoft 365 help (CA and US).

### Next steps
1. `/home-support/virus-removal` (incl. scam clean-up), `email-help`
2. `phone-tablet-help`, `smart-tv-streaming-help`, `wifi-extender-setup`, `smart-home-camera-help`
3. Brand pages: computer-help/mac, printer-help/hp, wifi-router-help/xfinity, spectrum, tp-link, netgear
4. Blog: "How to tell if a tech support call is a scam"

## 2026-10-13
- Added `/home-support/virus-removal/` ("Virus, Pop-up and Scam Clean-up Help"): large call buttons, problem cards (fake virus pop-ups, browser hijacks, remote-access software left by scammers, account security), a "do this first" checklist if a scammer had access (disconnect, call bank, change passwords from another device, report to the Canadian Anti-Fraud Centre / ReportFraud.ftc.gov), honest limits (cannot recover money, cannot guarantee every threat found), FAQ, price/CAD note, hours, BC phone note, brand disclaimer top and bottom, Service + Offer + FAQPage + Breadcrumb JSON-LD.
- Linked from the hub intro, computer-help FAQ and the footer of all home-support pages; added to `sitemap.xml`.
- `scripts/seo_audit.py`: 0 errors.
- Target keywords: virus removal help, fake virus pop-up, remove scammer remote access, tech support scam clean-up (CA and US).

### Next steps
1. `/home-support/email-help`
2. `phone-tablet-help`, `smart-tv-streaming-help`, `wifi-extender-setup`, `smart-home-camera-help`
3. Brand pages: computer-help/mac, printer-help/hp, wifi-router-help/xfinity, spectrum, tp-link, netgear
4. Blog: "How to tell if a tech support call is a scam"

## 2026-10-14
- Added `/home-support/email-help/` ("Remote Email and Account Help"): large call buttons, problem cards (Outlook/Gmail/Yahoo/iCloud setup, email stopped working, locked-out accounts, passwords, two-factor, contacts/full mailbox), a "try this first" checklist, honest limits (we cannot reset or unlock accounts; only the provider can), FAQ incl. phishing-style "account will be closed" emails, price/CAD note, hours, BC phone note, brand disclaimer top and bottom, Service + Offer + FAQPage + Breadcrumb JSON-LD.
- Linked from the hub computer card and computer-help page; "Email help" added to the footer of all home-support pages; added to `sitemap.xml`.
- Target keywords: email help, Outlook setup help, Gmail locked out, Yahoo mail not working, two-factor setup help (CA and US).

### Next steps
1. `phone-tablet-help`, `smart-tv-streaming-help`, `wifi-extender-setup`, `smart-home-camera-help`
2. Brand pages: computer-help/mac, printer-help/hp, wifi-router-help/xfinity, spectrum, tp-link, netgear
3. Blog: "How to tell if a tech support call is a scam"

## 2026-10-15
- Added `/home-support/phone-tablet-help/` ("Remote Help with Your Phone or Tablet"): large call buttons, problem cards (new phone setup, moving to a new phone, photos and contacts, email on phone, Wi-Fi/Bluetooth/printing, everyday know-how), a "before you switch phones" checklist, honest limits (phone screen sharing varies; no passcode/activation-lock bypass; no hardware repair), FAQ incl. unexpected-text scam warning, price/CAD note, hours, BC phone note, brand disclaimer top and bottom, Service + Offer + FAQPage + Breadcrumb JSON-LD.
- Linked from the hub and "Phone & tablet help" added to the footer of all home-support pages; added to `sitemap.xml`.
- `scripts/seo_audit.py`: 0 errors.
- Target keywords: iPhone setup help, move to new phone, transfer photos to new phone, Android help, iPad help (CA and US).

### Next steps
1. `smart-tv-streaming-help`, `wifi-extender-setup`, `smart-home-camera-help`
2. Brand pages: computer-help/mac, printer-help/hp, wifi-router-help/xfinity, spectrum, tp-link, netgear
3. Blog: "How to tell if a tech support call is a scam", "How to move everything to a new iPhone"
- Owner confirmed 2026-10-15: phone support is offered by voice and with TeamViewer on phones/tablets. Updated phone-tablet-help (FAQ + JSON-LD, limits, "How we connect"); TODO resolved.

## 2026-10-16
- Added `/home-support/smart-tv-streaming-help/` ("Smart TV and Streaming Help, Over the Phone"): large call buttons, problem cards (TV Wi-Fi, Roku/Fire TV/Apple TV/Chromecast setup, apps and sign-ins, buffering, sound/remotes, casting), a "TV won't connect to Wi-Fi" checklist, honest limits (TVs guided by voice, no repairs, no pirated streams or subscriptions), FAQ, price/CAD note, hours, BC phone note, brand disclaimer top and bottom, Service + Offer + FAQPage + Breadcrumb JSON-LD.
- Linked from the hub intro and added "Smart TV & streaming help" to the footer of all home-support pages; added to `sitemap.xml`.
- `scripts/seo_audit.py`: 0 errors.
- Target keywords: smart TV won't connect to Wi-Fi, Roku setup help, Fire TV help, Chromecast setup, streaming keeps buffering (CA and US).
- Note: the page says TVs are helped by voice only (TeamViewer/Quick Assist/LogMeIn are not confirmed for TVs).

### Next steps
1. `wifi-extender-setup`, `smart-home-camera-help` (then update TV page to link the extender page)
2. Brand pages: computer-help/mac, printer-help/hp, wifi-router-help/xfinity, spectrum, tp-link, netgear
3. Blog: "How to tell if a tech support call is a scam", "Why does my printer say offline?"

## 2026-10-17
- Added `/home-support/wifi-extender-setup/` ("Wi-Fi Extender and Mesh Setup Help"): large call buttons, problem cards (extender vs mesh, placement, reconnecting devices, slow Wi-Fi in one room), a weak-Wi-Fi checklist (test in two places, router position, extender halfway), honest limits (no equipment sold, can't speed up the plan or fix provider issues), FAQ, price/CAD note, hours, BC phone note, brand disclaimer top and bottom, Service + Offer + FAQPage + Breadcrumb JSON-LD.
- Linked from the hub, Wi-Fi router page ("Mesh and extenders" card), smart TV page; "Wi-Fi extender setup" added to the footer of all home-support pages; added to `sitemap.xml`.
- Target keywords: wifi extender setup help, mesh wifi setup, wifi weak upstairs, wifi dead spots (CA and US).

### Next steps
1. `smart-home-camera-help` (Ring, Arlo, Google Nest)
2. Brand pages: computer-help/mac, printer-help/hp, wifi-router-help/xfinity, spectrum, tp-link, netgear
3. Blog: "How to tell if a tech support call is a scam", "Why does my printer say offline?", "Why is my Wi-Fi slow upstairs?"

## 2026-10-19
- Added `/home-support/smart-home-camera-help/` ("Doorbell, Camera and Smart Home Help"): large call buttons, problem cards (camera/doorbell offline, new device setup, reconnecting after a new router, alerts and sharing, Echo/Nest speakers, account security), a "camera offline" checklist, honest limits (no mounting, wiring or hardware repair; no access to other people's accounts; no equipment or subscriptions sold), FAQ incl. fake "your camera was hacked" message warning, price/CAD note, hours, BC phone note, brand disclaimer (Ring, Amazon Echo, Arlo, Google Nest) top and bottom, Service + Offer + FAQPage + Breadcrumb JSON-LD.
- Linked from the hub intro and the Wi-Fi extender page; "Smart home & camera help" added to the footer of all home-support pages; added to `sitemap.xml`.
- Target keywords: Ring doorbell offline help, Arlo camera offline, Nest camera won't connect, security camera setup help, smart speaker setup help (CA and US).

### Next steps
1. Brand pages: computer-help/mac, printer-help/hp, wifi-router-help/xfinity, spectrum, tp-link, netgear
2. Blog: "How to tell if a tech support call is a scam", "Why does my printer say offline?", "Why is my Wi-Fi slow upstairs?"
3. Later: ring/arlo/nest brand pages under smart-home-camera-help.

## 2026-10-21
- Added first brand page `/home-support/printer-help/hp/` ("Independent Help with Your HP Printer, $100 CAD Flat"): large call buttons, HP-specific problem cards and offline checklist (wireless light states, wireless test report, HP Smart app, HP's free Print and Scan Doctor on Windows), HP account / HP+ and cartridge-rule notes, honest limits, FAQ, price/CAD note, hours, BC phone note, HP-only disclaimer top and bottom, Service + Offer + FAQPage + Breadcrumb JSON-LD.
- Linked from a new "HP printers" card on `/home-support/printer-help/`; added to `sitemap.xml`.
- Target keywords: HP printer offline, HP Smart app help, HP printer Wi-Fi setup, HP printer scanning help (CA and US).

### Next steps
1. Brand pages: computer-help/mac, wifi-router-help/xfinity, spectrum, tp-link, netgear, printer-help/brother, canon, epson, computer-help/dell
2. Blog: "How to tell if a tech support call is a scam", "Why does my printer say offline?", "Why is my Wi-Fi slow upstairs?"
3. Later: ring/arlo/nest brand pages under smart-home-camera-help.

## 2026-10-22
- Added brand page `/home-support/computer-help/mac/` ("Independent Help with Your Mac, $100 CAD Flat"): large call buttons, Mac problem cards (slow Mac, storage full, macOS updates, new Mac setup with Migration Assistant, Time Machine backups), a slow-Mac checklist (restart, Storage, Login Items, Activity Monitor, updates, warning about "cleaner" pop-ups), Apple ID / older-Mac notes, honest limits (no hardware repair, cannot reset Apple ID or Mac passwords), FAQ, price/CAD note, hours, BC phone note, Apple-only disclaimer top and bottom, Service + Offer + FAQPage + Breadcrumb JSON-LD.
- Linked from `/home-support/computer-help/`; added to `sitemap.xml`.
- Target keywords: Mac running slow, Mac storage full, new Mac setup help, Migration Assistant help, macOS update stuck (CA and US).

### Next steps
1. Brand pages: wifi-router-help/xfinity, spectrum, tp-link, netgear, printer-help/brother, canon, epson, computer-help/dell
2. Blog: "How to tell if a tech support call is a scam", "Why does my printer say offline?", "Why is my Wi-Fi slow upstairs?"
3. Later: ring/arlo/nest brand pages under smart-home-camera-help.

## 2026-10-25
- Added brand page `/home-support/wifi-router-help/xfinity/` ("Independent Help with Your Xfinity Wi-Fi, $100 CAD Flat"): large call buttons, Xfinity problem cards (slow/dropping Wi-Fi, weak rooms, new password, Xfinity app, own router, screen-time pauses), a "slow or not working" checklist that separates home-signal problems from provider outages, Xfinity-specific notes (rented gateway vs own equipment, password change affects all devices, we never ask for the Xfinity account password), honest limits (no line/outage fixes, no account or billing changes), a "caller claiming to be your provider" warning, FAQ, price/CAD note, hours, BC phone note, Xfinity/Comcast-only disclaimer top and bottom, Service + Offer + FAQPage + Breadcrumb JSON-LD.
- Gateway light colours deliberately not described (vary by model; page points to Xfinity's own guide).
- Linked from the Xfinity/Spectrum card on `/home-support/wifi-router-help/`; added to `sitemap.xml`.
- Target keywords: Xfinity Wi-Fi slow, Xfinity Wi-Fi keeps dropping, change Xfinity Wi-Fi password, Xfinity own router help (US).

### Next steps
1. Brand pages: wifi-router-help/spectrum, tp-link, netgear, printer-help/brother, canon, epson, computer-help/dell
2. Blog: "How to tell if a tech support call is a scam", "Why does my printer say offline?", "Why is my Wi-Fi slow upstairs?"
3. Later: ring/arlo/nest brand pages under smart-home-camera-help.

## 2026-10-26
- Added brand page `/home-support/wifi-router-help/spectrum/` ("Independent Help with Your Spectrum Wi-Fi, $100 CAD Flat"): large call buttons, Spectrum problem cards (slow/dropping Wi-Fi, weak rooms, new password, My Spectrum app, own router, screen time), a "slow or not working" checklist (restart modem then router, cable test, outage check), Spectrum-specific notes (Spectrum-supplied equipment vs own, password change affects every device, we never ask for the Spectrum account password), honest limits, provider-impersonation warning, FAQ, price/CAD note, hours, BC phone note, Spectrum/Charter-only disclaimer top and bottom, Service + Offer + FAQPage + Breadcrumb JSON-LD.
- Unconfirmed claims (remote tool, payment methods, follow-up session) deliberately left out and marked with TODO comments. Note: the Xfinity page and possibly earlier pages still contain a "Remote tools" paragraph (Quick Assist/LogMeIn) and a payment/"up to two sessions" sentence that the owner has not confirmed; recommend a clean-up pass.
- Linked from the Xfinity/Spectrum card on `/home-support/wifi-router-help/`; added to `sitemap.xml`.
- Target keywords: Spectrum Wi-Fi slow, Spectrum Wi-Fi keeps dropping, change Spectrum Wi-Fi password, Spectrum own router help (US).

### Next steps
1. Clean-up pass: remove unconfirmed remote-tool/payment/two-session claims from earlier pages (or get owner confirmation).
2. Brand pages: wifi-router-help/tp-link, netgear, printer-help/brother, canon, epson, computer-help/dell
3. Blog: "How to tell if a tech support call is a scam", "Why does my printer say offline?", "Why is my Wi-Fi slow upstairs?"

## 2026-10-27
- Added brand page `/home-support/wifi-router-help/tp-link/` ("Independent Help with Your TP-Link Router or Deco, $100 CAD Flat"): large call buttons, problem cards (new Archer router, Deco mesh setup, weak rooms, replacing an old router, firmware, parental controls), a "slow or not working" checklist (cable to modem, restart order, Deco/Tether app, unit placement, cable test, factory-reset caution), TP-Link-specific notes (Archer vs Deco, TP-Link ID, double Wi-Fi behind provider equipment), honest limits, FAQ, price/CAD note, hours, BC phone note, TP-Link-only disclaimer top and bottom, Service + Offer + FAQPage + Breadcrumb JSON-LD. LED colours deliberately not described.
- Linked from the TP-Link card on `/home-support/wifi-router-help/`; added to `sitemap.xml`.
- `scripts/seo_audit.py`: 0 errors.
- Target keywords: TP-Link router setup help, TP-Link Deco setup, TP-Link Wi-Fi not working, Deco mesh weak signal (CA and US).
- Remote-tool and payment/follow-up-session TODO comments kept on this page, matching Spectrum (earlier log entries record owner confirmation; the clean-up pass below should reconcile).

### Next steps
1. Clean-up pass: reconcile remote-tool/payment/two-session wording across pages with owner-confirmed facts.
2. Brand pages: wifi-router-help/netgear, printer-help/brother, canon, epson, computer-help/dell
3. Blog: "How to tell if a tech support call is a scam", "Why does my printer say offline?", "Why is my Wi-Fi slow upstairs?"

## 2026-10-30
- Added brand page `/home-support/wifi-router-help/netgear/` ("Independent Help with Your Netgear Router or Orbi, $100 CAD Flat"): large call buttons, Netgear problem cards (new Nighthawk router, Orbi mesh and satellites, weak rooms, replacing an old router, firmware, parental controls with a note that some filtering features are paid subscriptions), a "slow or not working" checklist (cable to modem, restart order, routerlogin.net / Orbi app status, satellite placement halfway, cable test, factory-reset caution), Netgear-specific notes (Nighthawk vs Orbi, Netgear account vs router admin password, double Wi-Fi behind provider equipment), honest limits, FAQ, price/CAD note, hours, BC phone note, Netgear-only disclaimer top and bottom, Service + Offer + FAQPage + Breadcrumb JSON-LD. LED colours deliberately not described.
- Linked from the Netgear card on `/home-support/wifi-router-help/`; added to `sitemap.xml`.
- Target keywords: Netgear router setup help, Netgear Orbi setup, Orbi satellite not connecting, Netgear Wi-Fi not working (CA and US).
- Remote-tool / payment / follow-up-session TODO comments kept on this page, as on TP-Link; clean-up pass still pending.

### Next steps
1. Clean-up pass: reconcile remote-tool/payment/two-session wording across pages with owner-confirmed facts.
2. Brand pages: printer-help/brother, canon, epson, computer-help/dell
3. Blog: "How to tell if a tech support call is a scam", "Why does my printer say offline?", "Why is my Wi-Fi slow upstairs?"

## 2026-11-01
- Added brand page `/home-support/printer-help/brother/` ("Independent Help with Your Brother Printer, $100 CAD Flat"): large call buttons, problem cards (Wi-Fi, offline, scanning, toner/drum messages, phone printing, new router), an "offline: what to check" checklist (screen signal, restart order, WLAN report, same network, Setup Wizard after a Wi-Fi password change, duplicate printer entries, software only from Brother's site), Brother-specific notes (toner vs drum, printer's own label password, all-in-one machines), honest limits, FAQ, price/CAD note, hours, BC phone note, Brother-only disclaimer top and bottom, never-call-first statement, Service + Offer + FAQPage + Breadcrumb JSON-LD.
- Deliberately omitted the unconfirmed remote-tool name, payment methods and "two sessions" wording; TODO comments added on the page.
- Linked from the printer hub and the HP page; added to `sitemap.xml`.
- Target keywords: Brother printer offline, Brother printer won't scan, Brother replace toner message, Brother printer Wi-Fi setup (CA and US).

### Next steps
1. Clean-up pass: remove unconfirmed "Remote tools" (Quick Assist/LogMeIn) and payment/"two sessions" wording from earlier pages (list below).
2. Brand pages: printer-help/canon, epson, computer-help/dell
3. Blog: "How to tell if a tech support call is a scam", "Why does my printer say offline?", "Why is my Wi-Fi slow upstairs?"

## 2026-11-02
- Added brand page `/home-support/printer-help/canon/` ("Independent Help with Your Canon Printer, $100 CAD Flat"): large call buttons, problem cards (Wi-Fi, offline, scanning, ink and print quality, phone printing, new router), an "offline: what to check" checklist (screen/light, restart order, network details, same network, redo Wi-Fi setup or Canon PRINT app, duplicate printer entries, software only from Canon's site), Canon-specific notes (PIXMA/MAXIFY inkjet vs G-series ink tanks vs imageCLASS laser, support codes and which need a repair shop, third-party ink), honest limits, FAQ, price/CAD note, hours, BC phone note, Canon-only disclaimer top and bottom, never-call-first statement, Service + Offer + FAQPage + Breadcrumb JSON-LD. Specific support codes and light colours deliberately not listed (vary by model).
- Linked from the printer hub and the Brother page; added to `sitemap.xml`.
- Unconfirmed remote-tool / payment / follow-up TODO comments kept on the page.
- Target keywords: Canon printer offline, Canon PIXMA won't connect to Wi-Fi, Canon printer won't scan, Canon printer support code (CA and US).

### Next steps
1. Clean-up pass: remove unconfirmed "Remote tools" (Quick Assist/LogMeIn) and payment/"two sessions" wording from earlier pages.
2. Brand pages: printer-help/epson, computer-help/dell
3. Blog: "How to tell if a tech support call is a scam", "Why does my printer say offline?", "Why is my Wi-Fi slow upstairs?"

## 2026-11-03
- Added brand page `/home-support/printer-help/epson/` ("Independent Help with Your Epson Printer, $100 CAD Flat"): large call buttons, problem cards (Wi-Fi, offline, scanning, ink and maintenance box messages, phone printing, new router), an "offline: what to check" checklist, Epson-specific notes (EcoTank refillable tanks vs Expression/WorkForce cartridges, maintenance box, refilling and third-party ink, Epson Smart Panel app), honest limits, FAQ, price/CAD note, hours, BC phone note, Epson-only disclaimer top and bottom, never-call-first statement, Service + Offer + FAQPage + Breadcrumb JSON-LD. Specific error codes and light colours deliberately not listed (vary by model).
- Linked from the printer hub and the Canon page; added to `sitemap.xml`.
- Remote-tool / payment / follow-up TODO comments kept on the page.
- Target keywords: Epson printer offline, Epson EcoTank setup, Epson printer won't scan, Epson maintenance box full (CA and US).
- Not done: clean-up pass. Earlier log entries (2026-10-08 to 10-15) record owner confirmation of Quick Assist/LogMeIn/TeamViewer, card payments and two sessions per fee; the standing brief lists these as unconfirmed. Left as is; owner should confirm (see PR).

### Next steps
1. Owner to confirm remote tools / payment / two-session wording; then reconcile all pages.
2. Brand page: computer-help/dell
3. Blog: "How to tell if a tech support call is a scam", "Why does my printer say offline?", "Why is my Wi-Fi slow upstairs?"

## 2026-11-04
- Added brand page `/home-support/computer-help/dell/` ("Independent Help with Your Dell Computer, $100 CAD Flat"): large call buttons, problem cards (slow Dell, charging and battery, updates and drivers, new setup, backups, pop-ups), a "won't charge: what to check" checklist, Dell-specific notes (Service Tag, drivers from Dell's own site only, preinstalled Dell apps, BIOS caution, older Dells and Windows 11), honest limits, FAQ, price/CAD note, hours, BC phone note, Dell-only disclaimer top and bottom, never-call-first statement, Service + Offer + FAQPage + Breadcrumb JSON-LD.
- Unconfirmed remote tool / payment / follow-up wording omitted; one TODO comment on the page.
- Linked from the computer-help hub and the Mac page; added to `sitemap.xml`.
- Target keywords: Dell laptop slow, Dell laptop not charging, Dell Service Tag, Dell new computer setup (CA and US).

### Next steps
1. Owner to confirm remote tools / payment / two-session wording; then reconcile all pages (Mac page still names LogMeIn and two sessions).
2. Brand pages: Lenovo, HP computers, wifi-router-help/brother-free options (D-Link, Linksys, Eero), ISP pages (Rogers, Bell)
3. Blog: "How to tell if a tech support call is a scam", "Why does my printer say offline?", "Why is my Wi-Fi slow upstairs?"

## 2026-11-05
- Added the first home-user blog post `/blog/is-this-tech-support-call-a-scam` ("How to Tell if a Tech Support Call Is a Scam"): plain-language "if it is happening now" steps, seven warning signs, what to do if they already let someone in or paid, how to judge whether a helper is honest (with a note that the reader needn't choose Clearpine), short Q&A, CAFC and ReportFraud.ftc.gov reporting, price/CAD note, hours, BC phone note, never-call-first statement, Microsoft/Apple non-affiliation disclaimer top and bottom, Breadcrumb + BlogPosting JSON-LD, call buttons top and bottom.
- Linked from the seniors scam section, the virus-removal page and the blog index; added to `sitemap.xml`.
- Target keywords: is this tech support call a scam, how to tell if a tech support call is real, fake virus pop-up what to do, tech support scam what to do if I paid (CA and US).
- Owner TODO comment (remote tool, payment methods, follow-up sessions) kept on the post.

### Next steps
1. Owner to confirm remote tools / payment / two-session wording; then reconcile all pages (Mac page still names LogMeIn and two sessions).
2. Blog: "Why does my printer say offline?", "Why is my Wi-Fi slow upstairs?", "How to move everything to a new iPhone"
3. Brand pages: Lenovo, HP computers, D-Link, Linksys, Eero, ISP pages (Rogers, Bell)

## 2026-11-06
- Added blog post `/blog/why-does-my-printer-say-offline` ("Why Does My Printer Say Offline? Simple Fixes"): plain-language steps (restart everything, same Wi-Fi / guest network, Windows "Use Printer Offline" setting, Mac remove and re-add, Windows re-add), reasons it keeps going offline, when to ask for help, price/CAD note, hours, BC phone note, never-call-first statement, Microsoft/Apple non-affiliation disclaimer top and bottom, Breadcrumb + BlogPosting JSON-LD, call buttons top and bottom.
- Linked from the printer hub and the blog index; added to `sitemap.xml`.
- Target keywords: why does my printer say offline, printer offline Windows 11, printer offline Mac, printer keeps going offline (CA and US).
- Owner TODO comment (remote tool, payment methods) kept on the post.

### Next steps
1. Owner to confirm remote tools / payment / two-session wording; then reconcile all pages (Mac page still names LogMeIn and two sessions).
2. Blog: "Why is my Wi-Fi slow upstairs?", "How to move everything to a new iPhone"
3. Brand pages: Lenovo, HP computers, D-Link, Linksys, Eero, ISP pages (Rogers, Bell)

## 2026-11-09
- Added blog post `/blog/why-is-my-wifi-slow-upstairs` ("Why Is My Wi-Fi Slow Upstairs? Simple Fixes"): why signal fades between floors, five ordered fixes (restart, test next to router, move router, try 2.4 vs 5 band, extender vs mesh), other causes, honest limits (can't move a router or run a cable), price/CAD note, hours, BC phone note, never-call-first statement, Breadcrumb + BlogPosting JSON-LD, call buttons top and bottom. No brands named, so no brand disclaimer needed.
- Linked from the Wi-Fi & router hub and the blog index; added to `sitemap.xml`.
- Target keywords: why is my Wi-Fi slow upstairs, weak Wi-Fi in bedroom, Wi-Fi extender or mesh (CA and US).
- Owner TODO comment (remote tool, payment methods) kept on the post.

### Next steps
1. Owner to confirm remote tools / payment / two-session wording; then reconcile all pages (Mac page still names LogMeIn and two sessions).
2. Blog: "How to move everything to a new iPhone"
3. Brand pages: Lenovo, HP computers, D-Link, Linksys, Eero, ISP pages (Rogers, Bell)

## 2026-11-10
- Added blog post `/blog/how-to-move-everything-to-a-new-iphone` ("How to Move Everything to a New iPhone"): before-you-start checklist, three ways to move (Quick Start phone-to-phone, iCloud backup, Android via Move to iOS), after-the-move checks, common snags, honest limits (no passcode/Apple ID bypass), price/CAD note, hours, BC phone note, never-call-first statement, Apple/Google disclaimer top and bottom, Breadcrumb + BlogPosting JSON-LD.
- Linked from the phone & tablet page checklist and the blog index; added to `sitemap.xml`.
- Target keywords: how to move everything to a new iPhone, transfer old iPhone to new iPhone, Android to iPhone transfer (CA and US).
- Owner TODO comment (remote tool, payment methods) kept on the post.

### Next steps
1. Owner to confirm remote tools / payment / two-session wording; then reconcile all pages (Mac page still names LogMeIn and two sessions).
2. Brand pages: Lenovo, HP computers, D-Link, Linksys, Eero, ISP pages (Rogers, Bell)
3. Later: ring/arlo/nest brand pages; Samsung Galaxy / iPhone brand pages under phone-tablet-help.

## 2026-11-11
- Added brand page `/home-support/computer-help/lenovo/` ("Independent Help with Your Lenovo Computer, $100 CAD Flat"): large call buttons with hours, problem cards (battery stops partway, camera shows black, function keys, slow Lenovo, new setup, pop-ups), a "battery stops at 60 percent or won't charge" checklist (Conservation Mode / charge threshold in Lenovo Vantage, socket, USB-C charging port, charger wattage), Lenovo-specific notes (Vantage, camera privacy cover, Fn + Esc function lock, S/N and MT sticker, drivers from Lenovo only, IdeaPad pinhole recovery button caution), honest limits, FAQ, price/CAD note, hours, BC phone note, family-member note, Lenovo/Dell/Microsoft disclaimer top and bottom, never-call-first statement, Service + Offer + FAQPage + Breadcrumb JSON-LD.
- Linked from the computer-help hub and the Dell page (Dell disclaimers updated to name Lenovo too); added to `sitemap.xml` (hub and Dell lastmod bumped).
- Owner TODO comment (remote tool, payment methods, multi-session) kept on the page.
- Target keywords: Lenovo laptop battery stuck at 60 percent, Lenovo camera not working black screen, Lenovo Fn keys, Lenovo laptop slow, ThinkPad / IdeaPad help (CA and US).

### Next steps
1. Owner to confirm remote tools / payment / two-session wording; then reconcile all pages (Mac page still names LogMeIn and two sessions).
2. Brand pages: HP computers, D-Link, Linksys, Eero, ISP pages (Rogers, Bell)
3. Later: Ring/Arlo/Nest brand pages; Samsung Galaxy / iPhone brand pages under phone-tablet-help.

## 2026-11-12
- Added brand page `/home-support/computer-help/hp/` ("Independent Help with Your HP Computer, $100 CAD Flat"): large call buttons with hours, problem cards (touchpad stopped working, slow HP, updates and drivers, new setup, hardware test, pop-ups), an "HP laptop touchpad not working" checklist (top-left corner double-tap light, touchpad key, Windows Touchpad setting, driver from HP only, swollen-battery warning), HP-specific notes (HP Support Assistant, S/N and P/N sticker, HP PC Hardware Diagnostics via Esc menu, caution on recovery options, trial software), honest limits, FAQ, price/CAD note, hours, BC phone note, family-member note, HP/Dell/Lenovo/Microsoft disclaimer top and bottom, never-call-first statement, Service + Offer + FAQPage + Breadcrumb JSON-LD. Points HP printer visitors to the HP printer page.
- Linked from the computer-help hub, Dell, Lenovo and HP printer pages (Dell and Lenovo disclaimers updated to name HP); added to `sitemap.xml` (lastmod bumped on the linking pages).
- Owner TODO comment (remote tool, payment methods, multi-session) kept on the page.
- Target keywords: HP laptop touchpad not working, HP laptop slow, HP Support Assistant, HP serial number, HP hardware diagnostics, HP Pavilion / EliteBook help (CA and US).

### Next steps
1. Owner to confirm remote tools / payment / two-session wording; then reconcile all pages (Mac page still names LogMeIn and two sessions).
2. Brand pages: D-Link, Linksys, Eero, ISP pages (Rogers, Bell); computers: ASUS, Acer, Microsoft Surface
3. Later: Ring/Arlo/Nest brand pages; Samsung Galaxy / iPhone brand pages under phone-tablet-help.

## 2026-11-12 (second run, on owner request: Microsoft 365 / O365)
- Added service page `/home-support/microsoft-365-help/` ("Independent Help with Microsoft 365 at Home, $100 CAD Flat"): mentions the old "Office 365" name, problem cards (Unlicensed Product, new computer install, Outlook, OneDrive full, Family sharing, renewal scams), a "before you call" checklist (Microsoft account email, phone for codes, subscription vs one-time purchase; work/school accounts belong to their IT staff; small businesses pointed to /services), plain-words notes (only use microsoft.com / office.com, free web versions exist), what remote support can't do (no licence sales, no piracy, no account recovery without details, no refunds), FAQ, price/CAD, hours, BC phone note, never-call-first statement, Microsoft/Apple disclaimer top and bottom, Service + Offer + FAQPage + Breadcrumb JSON-LD.
- Added three home-user blog posts (Breadcrumb + BlogPosting JSON-LD, call buttons top and bottom, Microsoft disclaimer top and bottom):
  - `/blog/microsoft-365-unlicensed-product`: "Word or Excel Says 'Unlicensed Product'? How to Fix It"
  - `/blog/onedrive-storage-full`: "OneDrive or Outlook Storage Full? What to Do" (sync-delete warning, safe clean-up order)
  - `/blog/microsoft-365-renewal-email-scam`: "Is That Microsoft 365 Renewal Email a Scam? How to Tell" (callback scam, safe check, CAFC / ReportFraud.ftc.gov)
- Linked from the home-support hub, computer-help, email-help, virus-removal and the blog index; all four URLs added to `sitemap.xml`. Kept to home users only; business Microsoft 365 stays with the MSP routines.
- Target keywords (CA and US): Microsoft 365 help for home, Office 365 support home user, Word unlicensed product, Excel unlicensed product fix, OneDrive storage full, Outlook.com storage full, Microsoft 365 renewal email scam, fake Microsoft invoice email.
- Owner TODO comments (remote tool, payment methods, multi-session) kept on all four pages.

### Next steps
1. Owner to confirm remote tools / payment / two-session wording (email-help and virus-removal still say "up to two remote sessions").
2. Possible Microsoft 365 follow-ups: "Outlook keeps asking for my password", "How to install Microsoft 365 on a new computer", "Microsoft 365 Family sharing explained".
3. Brand pages: D-Link, Linksys, Eero, ISP pages (Rogers, Bell); computers: ASUS, Acer, Microsoft Surface.

## 2026-11-13
- Added ISP page `/home-support/wifi-router-help/rogers/` ("Independent Help with Your Rogers Wi-Fi, $100 CAD Flat"), the first Canadian ISP page. It has large call buttons with hours and cards for six problems: slow or dropping Wi-Fi, weak rooms, finding or changing the password, reconnecting devices, moving from Shaw, and using your own router in bridge mode. A "slow or not working" checklist covers restarting the gateway, checking for an outage, testing next to the gateway, placement and the password sticker. Rogers notes cover the gateway being modem plus router, Rogers pods, former Shaw customers in the four western provinces getting Rogers equipment, and the fact that we never ask for the Rogers account password. Also on the page: honest limits, a 7-question FAQ, a warning about callers posing as Rogers (with a link to the CAFC and the scam blog post), price with the CAD note, hours, the BC phone note for US family, the family-member note, the Rogers/Shaw disclaimer at top and bottom, the never-call-first statement at top and bottom, and Service + Offer + FAQPage + Breadcrumb JSON-LD.
- Deliberately left out: exact app names, gateway model names and light colours (these vary and change). The page says "the Rogers app" in general terms.
- Linked from the Canadian ISP card on the Wi-Fi & router hub. Added to `sitemap.xml` and bumped the hub's lastmod.
- Owner TODO comment (remote tool, payment methods, follow-up sessions) is on the page.
- Target keywords (CA): Rogers Wi-Fi slow, Rogers Wi-Fi password, Rogers gateway restart, Rogers pods weak signal, Rogers bridge mode own router, Shaw to Rogers Wi-Fi. Cities: Toronto, Ottawa, Calgary, Edmonton, Vancouver.

### Next steps
1. Owner to confirm remote tools / payment / two-session wording, then reconcile all pages. The Xfinity and Mac pages still name Quick Assist/LogMeIn, and Xfinity still says "all major credit and debit cards" and "up to two sessions".
2. Canadian ISP pages: Bell, Telus, Videotron. Routers: D-Link, Linksys, Eero. Computers: ASUS, Acer, Microsoft Surface.
3. Later: Ring/Arlo/Nest brand pages; Samsung Galaxy / iPhone brand pages under phone-tablet-help.

## 2026-11-14
- Added ISP page `/home-support/wifi-router-help/bell/` ("Independent Help with Your Bell Wi-Fi, $100 CAD Flat"), the second Canadian ISP page. It has large call buttons with hours and cards for six problems: slow or dropping Wi-Fi, weak rooms, finding or changing the password, reconnecting devices, wireless Fibe TV boxes losing their link, and your own router behind the Bell hub. A "slow or not working" checklist covers restarting the Home Hub, checking for an outage, cables (with a warning not to bend the fibre cable), testing next to the hub, and placement. Bell notes cover the Home Hub / Giga Hub being modem plus router, the separate fibre box in some homes, Wi-Fi pods and TV boxes depending on the hub (why your own router usually goes behind it, since a plain bridge mode isn't always offered), and the fact that we never ask for the Bell account password. Also on the page: honest limits (including no Fibe TV service fixes), a 7-question FAQ, a warning about callers posing as Bell (CAFC link and scam blog post), price with the CAD note, hours, the BC phone note, the family-member note, the Bell disclaimer and never-call-first statement at top and bottom, and Service + Offer + FAQPage + Breadcrumb JSON-LD.
- Deliberately left out: exact app names, hub model numbers, light colours and Advanced DMZ steps (these vary by hub and change).
- Linked from the Canadian ISP card on the Wi-Fi & router hub and from the Rogers page. Added to `sitemap.xml`; bumped hub and Rogers lastmod.
- Owner TODO comment (remote tool, payment methods, follow-up sessions) is on the page.
- Target keywords (CA): Bell Wi-Fi slow, Bell Home Hub password, Bell Giga Hub restart, Bell Wi-Fi pods weak signal, Bell Fibe TV box lost connection, own router with Bell. Cities: Toronto, Ottawa, Montreal, Halifax, Winnipeg.

### Next steps
1. Owner to confirm remote tools / payment / two-session wording, then reconcile all pages. The Xfinity and Mac pages still name Quick Assist/LogMeIn, and Xfinity still says "all major credit and debit cards" and "up to two sessions".
2. Canadian ISP pages: Telus, Videotron. Routers: D-Link, Linksys, Eero. Computers: ASUS, Acer, Microsoft Surface.
3. Housekeeping: several home-support sitemap lastmod values are older than the last page change (audit warnings); bump them in a small pass.
4. Later: Ring/Arlo/Nest brand pages; Samsung Galaxy / iPhone brand pages under phone-tablet-help.

## 2026-11-15
- Added ISP page `/home-support/wifi-router-help/telus/` ("Independent Help with Your Telus Wi-Fi, $100 CAD Flat"). Same layout as the Rogers page: large call buttons with hours, six problem cards (slow or dropping Wi-Fi, weak rooms, password, reconnecting devices, moving to PureFibre, your own router), a "slow or not working" checklist (restart the Wi-Fi Hub, leave the fibre cable alone, outage check, test next to the hub, placement, password sticker), Telus notes (Wi-Fi Hub, separate fibre box in some PureFibre homes, Boost Wi-Fi, Telus TV may depend on the hub, we never ask for the Telus account password), honest limits, a 7-question FAQ, a warning about callers posing as Telus (CAFC link and scam blog post), price with the CAD note, hours, BC phone note, family-member note, Telus disclaimer top and bottom, never-call-first statement, and Service + Offer + FAQPage + Breadcrumb JSON-LD.
- Deliberately left out: hub model names, app names and light colours (they vary and change).
- Linked from the Canadian ISP card on the Wi-Fi & router hub; added to `sitemap.xml` and bumped the hub's lastmod.
- Note: the Bell page (branch `seo/home-2026-11-14`) was still unmerged, so it was not repeated. Both branches edit the same hub line and sitemap area; when merging, keep both the Bell and Telus links/URLs.
- Owner TODO comment (remote tool, payment methods, follow-up sessions) is on the page.
- Target keywords (CA): Telus Wi-Fi slow, Telus Wi-Fi Hub password, restart Telus Wi-Fi Hub, Telus Boost Wi-Fi weak signal, Telus PureFibre Wi-Fi help, Telus own router. Cities: Vancouver, Victoria, Calgary, Edmonton.

### Next steps
1. Merge the pending Bell (11-14) and Microsoft 365 (11-12) branches, then link Rogers, Bell and Telus pages to each other.
2. Owner to confirm remote tools / payment / two-session wording, then reconcile all pages (Xfinity and Mac pages still name Quick Assist/LogMeIn; Xfinity still says "all major credit and debit cards" and "up to two sessions").
3. Next ISP/router pages: Videotron, then AT&T, Verizon Fios, Cox; routers: D-Link, Linksys, Eero. Computers: ASUS, Acer, Microsoft Surface.

## 2026-11-16
- Added ISP page `/home-support/wifi-router-help/videotron/` ("Independent Help with Your Videotron Wi-Fi, $100 CAD Flat"). Same layout as Rogers/Telus: large call buttons with hours (Eastern equivalent listed first for Quebec readers), six problem cards (slow or dropping Wi-Fi, weak rooms, password, reconnecting devices, moving to Helix, your own router), a "slow or not working" checklist (restart the gateway, leave the coax screwed in, outage check, test next to the gateway, placement, password sticker), Videotron notes (Helix gateway is modem plus router, Helix TV goes through the gateway, Wi-Fi pods, thick brick/plaster/stone walls in older Montreal and Quebec City homes, we never ask for the Videotron account password), honest limits, an 8-question FAQ (including a language question), a warning about callers posing as Videotron (CAFC link and scam blog post), price with the CAD note, hours, BC phone note, family-member note, Videotron/Rogers/Telus disclaimer top and bottom, never-call-first statement, and Service + Offer + FAQPage + Breadcrumb JSON-LD.
- Deliberately left out: gateway model names, exact app screens and light colours, and Freedom Home Internet (separate brand, different equipment).
- Linked from the Canadian ISP card on the Wi-Fi & router hub; the page links to the Rogers and Telus pages. Added to `sitemap.xml` and bumped the hub's lastmod.
- Owner TODOs on the page: remote tool, payment methods, follow-up sessions; and whether sessions can be offered in French (FAQ currently says "please ask" and suggests a bilingual family member can join).
- Target keywords (CA): Videotron Wi-Fi slow, Videotron Helix Wi-Fi password, restart Videotron Helix gateway, Videotron Wi-Fi pods weak signal, Videotron own router, Helix TV not working after router change. Cities: Montreal, Quebec City, Gatineau.

### Next steps
1. Merge pending Bell (#86) and Microsoft 365 (#81) PRs; then cross-link the Rogers, Bell, Telus and Videotron pages (updating each page's disclaimer to name the linked brands). Many stale duplicate home-support PRs (#3, #30, #34, #40, #42, #50, #52, #56, #70, #72) could be closed.
2. Owner to confirm remote tools / payment / two-session wording and French support, then reconcile all pages (Xfinity and Mac pages still name Quick Assist/LogMeIn; Xfinity still says "all major credit and debit cards" and "up to two sessions").
3. US ISP pages: AT&T, Verizon Fios, Cox. Routers: D-Link, Linksys, Eero. Computers: ASUS, Acer, Microsoft Surface.

## 2026-11-17
- Added ISP page `/home-support/wifi-router-help/att/` ("Independent Help with Your AT&T Wi-Fi, $100 CAD Flat"), the third US ISP page after Xfinity and Spectrum. Large call buttons with hours (Central/Eastern equivalents listed first for Texas, Georgia and Florida readers), the never-call-first statement and the AT&T disclaimer at top and bottom. Six problem cards (slow or dropping Wi-Fi, weak rooms, lost/new password, devices that won't connect, AT&T Wi-Fi extenders, your own router behind the gateway). An 8-step "slow or not working" checklist: safe power restart, don't press the reset hole (it can erase a custom Wi-Fi name/password), leave the fiber cable alone, outage check, test next to the gateway, placement, keep the gateway sticker (Wi-Fi password and settings code) private. AT&T notes: gateway = modem + router, Fiber vs older service, own router goes behind the gateway via IP Passthrough with gateway Wi-Fi turned off, AT&T Internet Air uses different equipment, we never ask for the AT&T account password. Honest limits, 7-question FAQ (including "someone called saying they're AT&T"), FTC ReportFraud.ftc.gov link and scam blog link, price with CAD note, hours, BC phone note, family-member/seniors link, Service + Offer + FAQPage + Breadcrumb JSON-LD.
- Deliberately left out: gateway model numbers, light colours, app screen names and the gateway settings address (vary by model and change).
- Linked from the US ISP card on the Wi-Fi & router hub; the page links to the Xfinity and Spectrum pages. Added to `sitemap.xml`; bumped the hub's lastmod.
- Owner TODOs on the page: remote tool, payment methods, follow-up sessions.
- Target keywords (US): AT&T Wi-Fi slow, AT&T Wi-Fi password, restart AT&T gateway, AT&T Fiber Wi-Fi weak upstairs, AT&T Wi-Fi extender setup, own router with AT&T IP Passthrough. Cities: Dallas, Houston, Atlanta, Miami, Chicago, Los Angeles.
- Note: Videotron (branch `seo/home-2026-11-16`) is still unmerged; this branch touches the same hub card area and sitemap neighbourhood. When merging, keep both the Videotron and AT&T links/URLs.

### Next steps
1. Merge pending Videotron (11-16) and Microsoft 365 (11-12) branches; then cross-link the Canadian ISP pages (and add AT&T to the Xfinity/Spectrum pages' related links, updating their disclaimers to name AT&T).
2. Owner to confirm remote tools / payment / two-session wording and French support, then reconcile all pages (Xfinity and Mac pages still name Quick Assist/LogMeIn; Xfinity still says "all major credit and debit cards" and "up to two sessions").
3. US ISP pages: Verizon Fios, Cox. Routers: D-Link, Linksys, Eero. Computers: ASUS, Acer, Microsoft Surface.
4. Housekeeping: bump stale home-support sitemap lastmod values (audit warnings).

## 2026-11-18
- Added ISP page `/home-support/wifi-router-help/verizon-fios/` ("Independent Help with Your Verizon Fios Wi-Fi, $100 CAD Flat"), the fourth US ISP page. Large call buttons with hours (Eastern equivalent listed first for New York / Northeast readers), the never-call-first statement and the Verizon disclaimer at top and bottom. Six problem cards (slow or dropping Wi-Fi, weak rooms, lost/new password, devices that won't connect, Fios extenders, your own router on Fios). An 8-step checklist: safe power restart, don't press the reset hole, leave the fiber box (ONT) alone and check the cable to the router, outage check, test next to the router, placement, keep the router sticker (Wi-Fi password and separate settings password) private. Fios notes: two boxes (ONT + Fios router), a beeping battery backup unit is about home-phone backup and not Wi-Fi or a hacker, your own router can often replace the Fios router but Fios TV boxes may need it (then add your system behind it), 5G Home Internet is different, we never ask for the Verizon account password. Honest limits (no Fios TV fixes), 7-question FAQ (including "what is the box in my garage" and "someone called saying they're Verizon"), FTC link, scam blog link, price with CAD note, hours, BC phone note, family-member/seniors link, Service + Offer + FAQPage + Breadcrumb JSON-LD.
- Deliberately left out: router model names, light colours, settings address and MoCA/coax configuration steps (vary by model and change).
- Linked from the US ISP card on the Wi-Fi & router hub and from the AT&T page. AT&T and Fios disclaimers now name all four US providers they link to. Added to `sitemap.xml`; bumped hub and AT&T lastmod.
- Owner TODOs on the page: remote tool, payment methods, follow-up sessions.
- Target keywords (US): Verizon Fios Wi-Fi slow, Fios router password, restart Fios router, Fios ONT box, Fios battery backup beeping, own router with Fios, Fios extender setup. Cities: New York, Philadelphia, Boston area, Washington DC area, Northern Virginia.
- Note: Videotron (`seo/home-2026-11-16`) and Microsoft 365 (`seo/home-2026-11-12-microsoft-365`) branches are still unmerged.

### Next steps
1. Merge pending Videotron and Microsoft 365 branches; then cross-link Canadian ISP pages, and add AT&T/Fios to the Xfinity and Spectrum pages' related links (updating their disclaimers).
2. Owner to confirm remote tools / payment / two-session wording and French support, then reconcile all pages (Xfinity and Mac pages still name Quick Assist/LogMeIn; Xfinity still says "all major credit and debit cards" and "up to two sessions").
3. US ISP page: Cox. Routers: D-Link, Linksys, Eero. Computers: ASUS, Acer, Microsoft Surface.
4. Housekeeping: bump stale home-support sitemap lastmod values (audit warnings).

## 2026-11-19
- Added ISP page `/home-support/wifi-router-help/cox/` ("Independent Help with Your Cox Wi-Fi, $100 CAD Flat"), the fifth US ISP page, which finishes the US ISP list. It has large call buttons with hours and a note for Arizona readers: most of Arizona stays on Mountain Standard Time, so in winter our hours there are 9 am – 9 pm and in summer they match Pacific Time. The never-call-first statement and the Cox disclaimer appear at top and bottom. Six problem cards: slow or dropping Wi-Fi, weak rooms, lost or new password, devices that won't connect, Panoramic Wifi pods, and your own router behind the gateway. An 8-step checklist covers a safe power restart, not pressing the reset hole, checking the coax cable is finger-tight, an outage check, testing next to the gateway, placement, and keeping the sticker private. Cox notes cover the gateway being modem plus router, the gateway usually sitting where the cable comes in (why pods or mesh are often easier than moving it), using your own router behind the gateway (some Cox app and pod features may switch off; your own modem must be Cox-supported), Cox TV being separate, and the fact that we never ask for the Cox account password. Also on the page: honest limits, a 7-question FAQ, the FTC link, the scam blog link, price with the CAD note, hours, the BC phone note, the family-member/seniors link, and Service + Offer + FAQPage + Breadcrumb JSON-LD.
- Deliberately left out: gateway model names, light colours, settings address, the approved-modem list and exact bridge-mode steps, because these vary and change.
- Linked from the US ISP card on the Wi-Fi & router hub and from the AT&T and Verizon Fios pages. Their disclaimers now name Cox. Added to `sitemap.xml`; bumped the lastmod for the hub, AT&T and Fios.
- Owner TODOs on the page: remote tool, payment methods, follow-up sessions.
- Target keywords (US): Cox Wi-Fi slow, Cox Wi-Fi password, restart Cox gateway, Cox Panoramic Wifi pods setup, Cox Wi-Fi weak upstairs, own router with Cox. Cities and areas: Phoenix, Tucson, Las Vegas, San Diego, Orange County, Oklahoma City, Hampton Roads VA, Rhode Island, New Orleans, Omaha.
- Note: the Videotron (`seo/home-2026-11-16`) and Microsoft 365 (`seo/home-2026-11-12-microsoft-365`) branches are still unmerged.

### Next steps
1. Merge the pending Videotron and Microsoft 365 branches. Then cross-link the Canadian ISP pages, and add AT&T, Fios and Cox to the related links on the Xfinity and Spectrum pages (updating their disclaimers).
2. The owner needs to confirm the remote tools, payment methods, two-session wording and French support; then reconcile all pages. The Xfinity and Mac pages still name Quick Assist/LogMeIn, and Xfinity still says "all major credit and debit cards" and "up to two sessions".
3. Routers: D-Link, Linksys, Eero. Computers: ASUS, Acer, Microsoft Surface. Later: Ring/Arlo/Nest and Samsung Galaxy/iPhone brand pages.
4. Housekeeping: bump stale home-support sitemap lastmod values (audit warnings).

## 2026-11-20
- Added router brand page `/home-support/wifi-router-help/eero/` ("Independent Help with Your Eero Mesh Wi-Fi, $100 CAD Flat"), the first of the remaining router brands (D-Link, Linksys, Eero). Same layout as the TP-Link page. It has large call buttons with hours, plus the never-call-first statement and the eero/Amazon disclaimer at top and bottom. Six problem cards cover new setup, weak rooms, an eero showing offline, app sign-in trouble, changing the Wi-Fi name or password, and eero behind a provider's modem. An 8-step checklist covers one device or all, finding the gateway eero, restarting in order, reading the app, the light (steady white = fine, red on the gateway = no internet), placement, a cable test and reset caution. The "specific to eero" notes say it is app-only with no computer settings page, that sign-in uses one-time codes you should never read to a caller, that Amazon ownership makes account linking optional, that a provider's modem can create two networks, and that some ISPs supply eero units. Also on the page: honest limits (we can't get into an eero account for you), a 7-question FAQ (including "someone asked for my sign-in code" and "do I need eero Plus"), CAFC and FTC report links, price with the CAD note, hours, the BC phone note, the family-member/seniors link, links to the TP-Link and Netgear pages, and Service + Offer + FAQPage + Breadcrumb JSON-LD.
- Deliberately left out: light colours beyond white/red, eero model names, exact bridge-mode steps and eero Plus pricing (these vary and change).
- Linked from the Eero card on the Wi-Fi & router hub. Added to `sitemap.xml`; bumped the hub's lastmod.
- Owner TODOs on the page: remote tool, payment methods, follow-up sessions.
- Target keywords (CA + US): eero setup help, eero Wi-Fi slow, eero offline, eero red light, can't log in to eero app, eero verification code, eero with Rogers/Bell/Xfinity modem, eero weak signal upstairs.

### Next steps
1. Merge the pending Videotron (#90) and Microsoft 365 (#81) branches. Many older home-support PRs (#3, #30, #34, #40, #42, #50, #52, #56, #70, #72) look superseded by work already on main; the owner may want to close them.
2. Owner to confirm remote tools, payment methods, two-session wording and French support, then reconcile all pages.
3. Routers: Linksys (Velop), D-Link, Google Nest Wifi, ASUS. Computers: ASUS, Acer, Microsoft Surface. Add AT&T/Fios/Cox to the Xfinity and Spectrum related links.

## 2026-11-21
- Added router brand page `/home-support/wifi-router-help/linksys/` ("Independent Help with Your Linksys Router or Velop, $100 CAD Flat"). Same layout as the TP-Link page. It has large call buttons with hours, and the never-call-first statement and the Linksys disclaimer (which also names TP-Link, Netgear, Xfinity, Spectrum, Rogers and Bell, since the page links to them) at top and bottom. Six problem cards: Velop setup, a node with a red or yellow light, weak rooms, Linksys app sign-in, a new Wi-Fi name or password, and older routers. An 8-step checklist covers one device or all, finding the main node, the internet-port cable, restarting in order, lights (steady blue = fine, red = lost connection, yellow = too far, "on most models"), placement, a cable test and reset caution. The "specific to Linksys" notes cover Velop vs single routers, the app account vs Wi-Fi vs router password, using Linksys behind an ISP box (with links to the Xfinity, Spectrum, Rogers and Bell pages), and older models that no longer get updates (we tell you honestly; replacing is your choice). Also on the page: honest limits, a 7-question FAQ (including "someone called saying my Linksys was hacked"), CAFC and FTC links, the scam blog link, price with the CAD note, hours, the BC phone note, the family-member/seniors note, links to TP-Link and Netgear, and Service + Offer + FAQPage + Breadcrumb JSON-LD.
- Deliberately left out: model numbers, the settings-page address, light meanings beyond blue/red/yellow, and Linksys subscription features or pricing (these vary and change).
- Linked from the Linksys card on the Wi-Fi & router hub. Added to `sitemap.xml`; bumped the hub's lastmod.
- Merge note: the eero branch (`seo/home-2026-11-20`) is still unmerged. It edits the hub card on the line next to the Linksys card, and the same hub lastmod line, so expect a small conflict: keep both card links and the newer lastmod (2026-11-21).
- Owner TODOs on the page: remote tool, payment methods, follow-up sessions.
- Target keywords (CA + US): Linksys Velop setup help, Linksys Velop red light, Velop yellow light, Linksys app can't log in, Linksys Wi-Fi slow, Linksys router password, old Linksys router update, Linksys behind Xfinity/Rogers modem.

### Next steps
1. Merge the pending eero (11-20), Videotron (#90) and Microsoft 365 (#81) branches. The owner may want to close the older superseded home-support PRs.
2. Owner to confirm remote tools, payment methods, two-session wording and French support, then reconcile all pages.
3. Routers: D-Link, Google Nest Wifi, ASUS. Computers: ASUS, Acer, Microsoft Surface. Add AT&T/Fios/Cox to the Xfinity and Spectrum related links; cross-link TP-Link/Netgear pages to Linksys and eero.
4. Housekeeping: bump stale home-support sitemap lastmod values (audit warnings).

## 2026-11-22
- Added router brand page `/home-support/wifi-router-help/google-nest-wifi/` ("Independent Help with Your Google Nest Wifi, $100 CAD Flat"). It uses the same layout as the Linksys page: large call buttons with hours, plus the never-call-first statement and the Google disclaimer (which also names Linksys, TP-Link, Netgear, Xfinity, Spectrum, Rogers and Bell, since the page links to them) at top and bottom. Six problem cards: setup, a yellow or orange light, weak rooms, moving from the old Google Wifi app to Google Home, guest Wi-Fi and Family Wi-Fi schedules, and a new Wi-Fi name or password. An 8-step checklist covers one device or all, finding the main router, the globe-port cable, restarting in order, lights (steady white = fine, pulsing yellow/orange = no internet, "on most models"), placing points, the Google Home speed test and reset caution. The Nest-specific notes cover Google Wifi / Nest Wifi / Nest Wifi Pro (Pro doesn't mix with the older units), everything running through the Google account (we never ask for the Google password or sign-in codes), using Nest behind an ISP box (bridge mode turns off the points), and automatic updates (nobody needs remote access to "update" it, which works as an anti-scam point). Also on the page: honest limits, a 7-question FAQ (including "someone called saying they're from Google"), CAFC and FTC links, the scam blog link, price with the CAD note, hours, the BC phone note, the family-member/seniors note, links to Linksys, TP-Link, Netgear and the smart-home camera page (for Nest cameras), and Service + Offer + FAQPage + Breadcrumb JSON-LD.
- Deliberately left out: model numbers, light meanings beyond white/yellow/red, exact app menu names, and Google subscription features (these vary and change).
- Linked from the Google Nest Wifi card on the Wi-Fi & router hub (which had no link until now) and from the Linksys page. The Linksys disclaimer now names Google. Added to `sitemap.xml`; bumped the lastmod for the hub and Linksys.
- Merge note: the eero branch (`seo/home-2026-11-20`, #98) edits the hub card next to the Google Nest Wifi card and the same hub lastmod line. If they conflict, keep both card links and the newer lastmod.
- Owner TODOs on the page: remote tool, payment methods, follow-up sessions.
- Target keywords (CA + US): Google Nest Wifi setup help, Nest Wifi yellow light, Nest Wifi slow, Google Wifi app moved to Google Home, Nest Wifi Pro compatible with Google Wifi, Nest Wifi behind Xfinity/Rogers modem, Nest Wifi Family Wi-Fi schedule.

### Next steps
1. Merge the pending eero (#98), Videotron (#90) and Microsoft 365 (#81) branches. The owner may want to close the older superseded home-support PRs.
2. Owner to confirm remote tools, payment methods, two-session wording and French support, then reconcile all pages.
3. Routers: D-Link, ASUS. Computers: ASUS, Acer, Microsoft Surface. Add AT&T/Fios/Cox to the Xfinity and Spectrum related links; cross-link TP-Link/Netgear pages to Linksys, eero and Google Nest Wifi.
4. Housekeeping: bump stale home-support sitemap lastmod values (audit warnings).

## 2026-11-23
- Added computer brand page `/home-support/computer-help/surface/` ("Independent Help with Your Microsoft Surface, $100 CAD Flat"). It uses the same layout as the Lenovo page: large call buttons with hours, plus the Microsoft disclaimer (which also names Dell, HP and Lenovo, since the page links to them) and the never-call-first statement at top and bottom. Six problem cards: Surface Pro keyboard stopped working, won't charge, battery stops at 80%, pen or touchscreen, slow Surface, and new Surface setup. A 7-step "keyboard not working" checklist covers reseating the magnetic keyboard, cleaning the contacts, restarting, the on-screen keyboard for sign-in, Windows Update (where Surface fixes come from), the forced restart (hold power about 20 seconds "on most models") and knowing when it's a hardware job. The Surface-specific notes cover the magnetic charger and its light, the Surface app and the serial number under the kickstand, updates coming through Windows Update (no "driver updater" programs), some newer Surfaces using Arm chips (older programs and printer drivers may not work, so we check before you move), and "Microsoft will not call you" (scam link). Also on the page: honest limits, an 8-question FAQ (including "someone called saying they are from Microsoft"), CAFC and FTC links, the scam blog link, price with the CAD note, hours, the BC phone note, the family-member/seniors note, and Service + Offer + FAQPage + Breadcrumb JSON-LD.
- Deliberately left out: model numbers, exact Surface app menu names and UEFI steps, the connector light's colours and meanings, and warranty or repair prices (these vary and change).
- Linked from the computer-help hub and from the Lenovo and HP pages (both disclaimers already name Microsoft). Added to `sitemap.xml`; bumped lastmod for the computer-help hub, Lenovo and HP.
- Branched from `main` and touches no router pages, so it shouldn't conflict with the pending eero (#98) and Google Nest Wifi (11-22) branches. Only `sitemap.xml` (a different area) and this log are shared.
- Owner TODOs on the page: remote tool, payment methods, follow-up sessions.
- Target keywords (CA + US): Surface Pro keyboard not working, Surface won't charge, Surface battery stops at 80, Surface Pen not working, Surface black screen won't turn on, Surface serial number, new Surface setup help, Microsoft calling about virus scam.

### Next steps
1. Merge the pending eero (#98), Google Nest Wifi (11-22), Videotron (#90) and Microsoft 365 (#81) branches.
2. Owner to confirm remote tools, payment methods, two-session wording and French support, then reconcile all pages.
3. Computers: ASUS, Acer (then add a Surface link on the Dell page's related links). Routers: D-Link, ASUS. Printers: Lexmark, Xerox.
4. Housekeeping: bump stale home-support sitemap lastmod values (audit warnings).

## 2026-11-24
- Added computer brand page `/home-support/computer-help/asus/` ("Independent Help with Your ASUS Computer, $100 CAD Flat"). It uses the same layout as the Surface page: large call buttons with hours, plus the ASUS disclaimer (which also names Microsoft, Dell, HP and Lenovo, since the page links to them) and the never-call-first statement at top and bottom. Six problem cards: battery stops at 60% or 80%, touchpad stopped working, won't turn on, keys do the wrong thing (function lock), slow ASUS, new ASUS setup. A 7-step "touchpad not working" checklist covers the touchpad key (or Fn + it), unplugging a mouse, the Windows touchpad setting, restart, Windows Update/MyASUS updates, a forced power-off, and knowing when to stop (including the swollen-battery safety warning). ASUS-specific notes cover the MyASUS app, Battery Health Charging, Armoury Crate power modes on ROG/TUF gaming laptops, the S/N sticker and no "driver updater" programs, ASUS routers being a separate topic (link to the Wi-Fi hub), and "nobody from ASUS or Microsoft will call you". Also on the page: honest limits, an 8-question FAQ (including "won't turn on", the Fn + Esc function lock and the scam call), CAFC and FTC links, the scam blog link, price with the CAD note, hours, the BC phone note, the family-member/seniors note, and Service + Offer + FAQPage + Breadcrumb JSON-LD.
- Deliberately left out: model numbers, exact MyASUS menu names, which F-key toggles the touchpad on each model, BIOS steps and warranty or repair prices. "On many models" is used for the 40-second power-button reset and Fn + Esc.
- Linked from the computer-help hub, the Surface page and the Dell page. The Dell page now also links to Surface (a next step from 11-23); the Dell and Surface disclaimers now name every brand they link to. Added to `sitemap.xml`; bumped lastmod for the computer-help hub, Dell and Surface.
- Touches only computer-help pages, `sitemap.xml` (computer-help area) and this log, so it should not conflict with the pending eero (#98) and Google Nest Wifi (11-22) router branches.
- Owner TODOs on the page: remote tool, payment methods, follow-up sessions.
- Target keywords (CA + US): ASUS laptop battery not charging to 100, ASUS battery stuck at 80 / 60, ASUS touchpad not working, ASUS laptop won't turn on, ASUS function keys not working Fn lock, MyASUS help, ASUS VivoBook / ZenBook slow, new ASUS laptop setup help.

### Next steps
1. Merge the pending eero (#98), Google Nest Wifi (11-22), Videotron (#90) and Microsoft 365 (#81) branches.
2. Owner to confirm remote tools, payment methods, two-session wording and French support, then reconcile all pages.
3. Computers: Acer (then link it from the ASUS, Dell and Surface pages). Routers: D-Link, ASUS. Printers: Lexmark, Xerox.
4. Housekeeping: bump stale home-support sitemap lastmod values (audit warnings).

## 2026-11-25
- Added computer brand page `/home-support/computer-help/acer/` ("Independent Help with Your Acer Computer, $100 CAD Flat"). It uses the same layout as the ASUS page: large call buttons with hours, plus the Acer disclaimer (which also names Microsoft, Google, ASUS, Dell, HP and Lenovo) and the never-call-first statement at top and bottom. Six problem cards: won't turn on, battery stops at 80%, touchpad stopped working, slow Acer, updates and pop-ups, new Acer setup. A 7-step "Acer laptop won't turn on" checklist covers charging first, unplugging extras, holding the power button, the battery reset hole underneath ("many Acer laptops", paper clip, files not erased), checking for a screen-only fault, updates, and knowing when to stop (including the swollen-battery warning). A short touchpad tip covers Fn + the touchpad key ("often F7"). Acer-specific notes cover Acer Care Center / AcerSense, the battery charge limit, NitroSense/PredatorSense power modes, the S/N and SNID sticker with no "driver updater" programs, Acer Chromebooks being different, and "nobody from Acer or Microsoft will call you". Also on the page: honest limits, a 9-question FAQ, CAFC and FTC links, the scam blog link, price with the CAD note, hours, the BC phone note, the family-member/seniors note, and Service + Offer + FAQPage + Breadcrumb JSON-LD.
- Deliberately left out: model numbers, exact app menu names, how long to hold the reset pin on each model, BIOS steps and warranty or repair prices.
- Linked from the computer-help hub and from the ASUS, Dell and Surface pages (their disclaimers now name Acer). Added to `sitemap.xml`; bumped lastmod for the computer-help hub, ASUS, Dell and Surface.
- Owner TODOs on the page: remote tool, payment methods, follow-up sessions, and whether Chromebook (ChromeOS) support is offered.
- Target keywords (CA + US): Acer laptop won't turn on, Acer battery reset hole, Acer battery stuck at 80, Acer touchpad not working Fn F7, Acer Care Center / AcerSense help, Acer Aspire slow, Acer Nitro slow, Acer SNID serial number, new Acer laptop setup help.

### Next steps
1. Merge the pending eero (#98), Google Nest Wifi (11-22), Videotron (#90) and Microsoft 365 (#81) branches.
2. Owner to confirm remote tools, payment methods, two-session wording, French support and Chromebook support, then reconcile all pages.
3. Computer brand list is now complete. Routers: D-Link, ASUS. Printers: Lexmark, Xerox. Then phone/TV/camera brand pages (iPhone, Samsung Galaxy, Ring).
4. Housekeeping: bump stale home-support sitemap lastmod values (audit warnings); add Acer to HP and Lenovo related links.

## 2026-11-26
- Added router brand page `/home-support/wifi-router-help/asus/` ("Independent Help with Your ASUS Router or AiMesh, $100 CAD Flat"). Same layout as the Linksys page: large call buttons with hours, plus the never-call-first statement and the ASUS disclaimer (which also names Linksys, TP-Link, Netgear, Xfinity, Spectrum, Rogers and Bell, since the page links to them) at top and bottom. Six problem cards: new router setup, red internet light, AiMesh/ZenWiFi, updates and security, parental controls, new Wi-Fi name or password. An 8-step checklist covers one device or all, the internet (WAN) light ("on many newer ASUS routers"), the WAN port cable, restarting in order, placement, a cable test, checking for a firmware update and reset caution. The ASUS-specific notes cover the ASUS Router app vs the web settings page, AiMesh, the many extra settings (ROG/TUF gaming models), keeping it updated (reported attacks on un-updated routers from several makers, including some ASUS models; change the sign-in password; keep remote access from the internet off), the two passwords, and using ASUS behind an ISP box. Also on the page: honest limits, an 8-question FAQ, CAFC and FTC links, the scam blog link, price with the CAD note, hours, the BC phone note, the family-member/seniors note, and Service + Offer + FAQPage + Breadcrumb JSON-LD.
- Deliberately left out: model numbers, the settings-page address, light meanings beyond "red internet light", specific vulnerabilities or botnet names, and AiProtection subscription details or prices (these vary and change).
- Linked from the ASUS card on the Wi-Fi & router hub, from the ASUS computer page (which used to send router questions to the general hub) and from the Linksys page (its disclaimer now names ASUS). Added to `sitemap.xml`; bumped lastmod for the Wi-Fi hub, Linksys and the ASUS computer page.
- Merge note: the pending eero and Google Nest Wifi branches also edit the hub card list and the hub lastmod line. If they conflict, keep all card links and the newest lastmod.
- Owner TODOs on the page: remote tool, payment methods, follow-up sessions.
- Target keywords (CA + US): ASUS router setup help, ASUS router red light, ASUS WAN light red, AiMesh setup, ZenWiFi setup help, ASUS router firmware update, ASUS router parental controls, ASUS router slow Wi-Fi, ASUS router behind Xfinity/Rogers modem.

### Next steps
1. Merge the pending eero (#98), Google Nest Wifi (11-22), Videotron (#90) and Microsoft 365 (#81) branches.
2. Owner to confirm remote tools, payment methods, two-session wording, French support and Chromebook support, then reconcile all pages.
3. Routers: D-Link (last on the router list). Printers: Lexmark, Xerox. Then phone/TV/camera brand pages (iPhone, Samsung Galaxy, Ring). Add ASUS to the TP-Link and Netgear related links (update their disclaimers).
4. Housekeeping: bump stale home-support sitemap lastmod values (audit warnings); add Acer to HP and Lenovo related links.

## 2026-11-27
- Added the first smart-home brand page, `/home-support/smart-home-camera-help/ring/` ("Independent Help with Your Ring Doorbell or Camera, $100 CAD Flat"). It uses the same layout as the Acer page: large call buttons with hours, plus the Ring disclaimer (which also names Amazon, Apple and Google, since the page mentions Ring's owner and iPhone/Android phones) and the never-call-first statement at top and bottom. Six problem cards: offline, new router or Wi-Fi password, battery drains fast, too many alerts or none, sharing with family, new Ring setup. A 7-step "Ring doorbell offline" checklist covers the battery level, testing Wi-Fi at the door, restarting the router, rejoining via Device Health, reading the signal number (closer to zero is better), having account details ready, and when it's wiring or hardware. There's also a cold-winter battery note, which matters for Canada and the northern US. Ring-specific notes cover Device Health, 2.4 GHz-only devices, battery vs wired, recordings needing a paid Ring plan (no prices stated; we don't sell plans), two-step verification codes (never read them to a caller), and "Ring or Amazon will not call you about a hacked camera". Also on the page: honest limits, a 9-question FAQ (including a verification-code scam question with CAFC and FTC links), price with the CAD note, hours, the BC phone note, the family-member/seniors note, and Service + Offer + FAQPage + Breadcrumb JSON-LD.
- Deliberately left out: model names and numbers, exact menu wording ("the option to reconnect or change the Wi-Fi network"), Ring plan names and prices, exact RSSI thresholds beyond the -45/-70 example, and light-ring colour meanings (these vary and change).
- Linked from the smart home & camera hub. Added to `sitemap.xml`; bumped the hub's lastmod (this cleared one stale-lastmod warning).
- Chose Ring over D-Link (the next item in the 11-26 log) because Ring gets more home-user searches and because four pending branches already edit the Wi-Fi hub card list. This branch touches no router pages, so it doesn't add to those conflicts.
- Noticed: the smart-home hub still says "we accept all major credit and debit cards" and "covers up to two remote sessions". Neither is confirmed, so it needs the owner reconciliation already listed. Not changed today.
- Owner TODOs on the page: remote tool, payment methods, follow-up sessions.
- Target keywords (CA + US): Ring doorbell offline, Ring doorbell not connecting to Wi-Fi, Ring new router reconnect, Ring battery draining fast, Ring battery cold weather (CA-heavy), Ring too many motion alerts, Ring shared user, Ring verification code scam, Ring doorbell setup help.

### Next steps
1. Merge the pending eero (#98), Google Nest Wifi (11-22), ASUS router (11-26), Videotron (#90) and Microsoft 365 (#81) branches.
2. Owner to confirm remote tools, payment methods, two-session wording, French support and Chromebook support, then reconcile all pages (including the smart-home hub's payment line).
3. Smart home: Arlo, Google Nest cameras/doorbells (cross-link with Ring). Routers: D-Link. Printers: Lexmark, Xerox. Phones: iPhone, Samsung Galaxy.
4. Housekeeping: bump stale home-support sitemap lastmod values (audit warnings); add Acer to HP and Lenovo related links; add ASUS to TP-Link and Netgear related links.

## 2026-11-28
- Added smart-home brand page `/home-support/smart-home-camera-help/arlo/` ("Independent Help with Your Arlo Camera or Doorbell, $100 CAD Flat"). It uses the same layout as the Ring page: large call buttons with hours, plus the Arlo disclaimer (which also names Netgear, Ring, Apple and Google, since the page mentions or links to them) and the never-call-first statement at top and bottom. Six problem cards: camera offline, new router or internet provider, battery drains fast, too many alerts or none, sharing with family, new Arlo setup. A 7-step "Arlo camera offline" checklist covers the battery, working out whether cameras use a base station/SmartHub or join Wi-Fi directly (the main thing that's different from Ring), restarting the hub, restarting the router, what to do after a new router (move the hub's cable vs rejoin each Wi-Fi camera), signal bars, and knowing when to stop. There's also a cold-winter note covering batteries and short winter days for solar panels. Arlo-specific notes cover hub vs direct Wi-Fi, 2.4 GHz, recordings and plans (cloud plan vs USB/memory card on some hubs, no prices, we don't sell plans), Arlo now being separate from Netgear (links to the Netgear router page), two-step verification codes and "nobody from Arlo will call you". Also on the page: honest limits, a 10-question FAQ (including a verification-code scam question with CAFC and FTC links), price with the CAD note, hours, the BC phone note, the family-member/seniors note, and Service + Offer + FAQPage + Breadcrumb JSON-LD.
- Deliberately left out: model names and numbers, exact menu names (e.g. what Arlo calls its sharing option), plan names and prices, exact charging temperature limits, and light colour meanings (these vary and change).
- Linked from the smart home & camera hub and from the Ring page (Ring disclaimer now also names Arlo). Added to `sitemap.xml`; bumped lastmod for the hub and Ring.
- Touches only smart-home pages, `sitemap.xml` (smart-home area) and this log, so it shouldn't conflict with the pending router branches.
- Owner TODOs on the page: remote tool, payment methods, follow-up sessions.
- Target keywords (CA + US): Arlo camera offline, Arlo camera not connecting to Wi-Fi, Arlo new router base station, Arlo SmartHub offline, Arlo battery draining fast, Arlo battery not charging cold (CA-heavy), Arlo too many motion alerts, Arlo share access family, Arlo verification code scam, Arlo camera setup help.

### Next steps
1. Merge the pending eero (#98), Google Nest Wifi (11-22), ASUS router (11-26), Videotron (#90) and Microsoft 365 (#81) branches.
2. Owner to confirm remote tools, payment methods, two-session wording, French support and Chromebook support, then reconcile all pages (including the smart-home hub's payment line).
3. Smart home: Google Nest cameras/doorbells (cross-link with Ring and Arlo). Routers: D-Link. Printers: Lexmark, Xerox. Phones: iPhone, Samsung Galaxy.
4. Housekeeping: bump stale home-support sitemap lastmod values (audit warnings); add Acer to HP and Lenovo related links; add ASUS to TP-Link and Netgear related links; consider adding an Arlo link on the Netgear page.

## 2026-11-29
- Added smart-home brand page `/home-support/smart-home-camera-help/google-nest/` ("Independent Help with Your Google Nest Camera or Doorbell, $100 CAD Flat"). It uses the same layout as the Ring and Arlo pages: large call buttons with hours, plus the disclaimer (naming Google (including Nest), Ring, Arlo and Apple) and the never-call-first statement at top and bottom. Six problem cards: offline, new router or Wi-Fi password, Nest app vs Google Home app, too many alerts or none, sharing with family, new Nest setup. A 7-step "Nest camera offline" checklist covers power/battery, testing Wi-Fi at the camera with mobile data off, restarting the camera and router, the new-router case (many Nest devices need a fresh setup; keeping the same Wi-Fi name and password avoids it), "don't reset yet" until the Google account password and sign-in code are at hand, and when it's wiring or hardware. There's also a cold-winter battery note. Nest-specific notes cover cameras living in the Google account (link to email help for lockouts), the Nest app to Google Home move, new Wi-Fi often meaning a fresh setup, video history and Nest Aware (no prices, we don't sell plans), Google Nest Wifi routers being a separate topic, and "nobody from Google will call you". Also on the page: honest limits (including chimes and transformers), an 11-question FAQ (including the doorbell chime/wiring question and a verification-code scam question with CAFC and FTC links), price with the CAD note, hours, the BC phone note, the family-member/seniors note, and Service + Offer + FAQPage + Breadcrumb JSON-LD.
- Deliberately left out: model names and generations, how many hours of free event history each model keeps, Nest Aware plan names and prices, exact charging temperature limits, light colour meanings, and exact menu wording.
- Linked from the smart home & camera hub and from the Ring and Arlo pages (their disclaimers already name Google). Added to `sitemap.xml`; bumped lastmod for the hub, Ring and Arlo. The Nest Wifi note links to the Wi-Fi hub because the Google Nest Wifi branch (11-22) is still unmerged; once it merges, point that link at `/home-support/wifi-router-help/google-nest-wifi/`.
- Owner TODOs on the page: remote tool, payment methods, follow-up sessions.
- Target keywords (CA + US): Nest camera offline, Nest doorbell offline, Nest doorbell not connecting to Wi-Fi, Nest camera new router, Nest camera change Wi-Fi, Nest app vs Google Home app, Nest doorbell battery draining / cold weather (CA-heavy), Nest too many notifications, Nest Aware do I need it, Nest doorbell chime not working, Google verification code scam, Nest camera setup help.

### Next steps
1. Merge the pending eero (#98), Google Nest Wifi (11-22), ASUS router (11-26), Videotron (#90) and Microsoft 365 (#81) branches; then update the Nest Wifi link on the Google Nest camera page.
2. Owner to confirm remote tools, payment methods, two-session wording, French support and Chromebook support, then reconcile all pages (including the smart-home hub's payment line).
3. Smart-home brand list is now complete. Next: phones (iPhone, Samsung Galaxy, Google Pixel), then routers (D-Link), printers (Lexmark, Xerox), TVs (Roku, Samsung/LG/Sony).
4. Housekeeping: bump stale home-support sitemap lastmod values (audit warnings); add Acer to HP and Lenovo related links; add ASUS to TP-Link and Netgear related links; consider an Arlo link on the Netgear page.

## 2026-11-30
- Added the first phone brand page, `/home-support/phone-tablet-help/iphone/` ("Independent Help with Your iPhone or iPad, $100 CAD Flat"). Same layout as the smart-home brand pages: large call buttons with hours, the disclaimer (naming Apple (iPhone, iPad, iCloud), Samsung and Google, since the page points Android users to the hub) and the never-call-first statement at top and bottom. Six problem cards: storage full, iCloud messages, Apple Account sign-in, new iPhone or iPad, easier to see and use, pop-ups and junk calendar events. A 7-step "iPhone storage full" checklist covers iPhone Storage in Settings, checking photos are saved before deleting anything, offloading apps, message attachments, emptying Recently Deleted, restarting, and knowing when to stop. It also explains iPhone storage vs iCloud storage and how a real "iCloud full" notice differs from the common phishing email. iPhone-specific notes cover the Apple Account (formerly Apple ID), a forgotten passcode meaning an erase and restore, Find My and Activation Lock, updates and older devices, and "Apple will not call you about a hacked iCloud". Also on the page: honest limits (no passcode bypass, no Activation Lock removal, hardware repairs, Apple account recovery), an 11-question FAQ (including fake virus pop-ups and junk calendar subscriptions, with CAFC and FTC links), price with the CAD note, hours, the BC phone note, the family-member/seniors note, "we never ask for codes or your passcode", and Service + Offer + FAQPage + Breadcrumb JSON-LD.
- Deliberately left out: iCloud plan names and prices, the exact free iCloud allowance, model-specific button combinations, and exact menu paths that changed between iOS versions (for example where Safari and Calendar settings sit). The page says menus "can differ a little".
- Linked from the phone & tablet hub (new "By brand" line), the Mac page and the "move everything to a new iPhone" blog post. Added to `sitemap.xml`; bumped lastmod for the phone hub (cleared a stale-lastmod warning), Mac and the blog post.
- Owner TODOs on the page: remote tool, payment methods, follow-up sessions, and how iPhone/iPad sessions run (talk-through only, or a screen-sharing app). Note: the phone hub still says "The fee covers up to two remote sessions for the same problem", which isn't confirmed; left for the owner reconciliation already listed.
- Target keywords (CA + US): iPhone storage full, iPhone storage vs iCloud storage, iCloud storage full scam email, forgot iPhone passcode help, locked out of Apple Account / Apple ID, new iPhone setup help, Quick Start transfer help, make text bigger on iPhone for seniors, fake virus pop-up iPhone, iPhone calendar spam, iPad help for seniors.

### Next steps
1. Merge the pending eero (#98), Google Nest Wifi (#102), ASUS router (#110), Videotron (#90) and Microsoft 365 (#81) branches; then update the Nest Wifi link on the Google Nest camera page.
2. Owner to confirm remote tools (including on phones), payment methods, two-session wording, French support and Chromebook support, then reconcile all pages (smart-home hub payment line, phone hub two-session line).
3. Phones: Samsung Galaxy, then Google Pixel (cross-link with the iPhone page). Then routers (D-Link), printers (Lexmark, Xerox), TVs (Roku, Samsung/LG/Sony).
4. Housekeeping: bump stale home-support sitemap lastmod values (audit warnings); add Acer to HP and Lenovo related links; add ASUS to TP-Link and Netgear related links; consider an Arlo link on the Netgear page.

## 2026-12-01
- Added phone brand page `/home-support/phone-tablet-help/samsung-galaxy/` ("Independent Help with Your Samsung Galaxy, $100 CAD Flat"). Same layout as the iPhone page: large call buttons with hours, the disclaimer (naming Samsung (Galaxy), Google (Android, Chrome, Google Photos) and Apple (iPhone)) and the never-call-first statement at top and bottom. Six problem cards: storage full, pop-ups and "virus" alerts, Samsung and Google accounts, new Galaxy, easier to see and use (Easy mode), battery and charging. The 7-step checklist is "Fake virus warnings on a Galaxy": don't tap or call, work out which browser (Samsung Internet vs Chrome), turn off that website's notifications in either browser, close tabs, look for unknown "cleaner/booster" apps, restart (side + volume-down), and when to stop. A short storage-full note covers Device care > Storage and the Gallery Recycle bin (about 30 days). Galaxy-specific notes cover the two accounts (Google needed after a reset; Samsung for Find My Mobile/Galaxy Store), "two of everything" (stores, browsers, photo apps), Smart Switch, Easy mode, forgotten PIN (Samsung remote unlock only if turned on beforehand; otherwise a reset plus the Google account check), update support ending on older models, and "Samsung will not call you". Honest limits include lock-screen bypass, Google account check after reset, hardware, account recovery and carrier unlocks. 11-question FAQ (including iPhone-to-Galaxy with the turn-off-iMessage tip, battery stopping at 80/85%, and a fake pop-up question with CAFC and FTC links), price with the CAD note, hours, BC phone note, family-member/seniors note, and Service + Offer + FAQPage + Breadcrumb JSON-LD.
- Deliberately left out: model names and numbers, One UI version numbers, the exact number of years of updates per model, exact menu paths beyond "menu names can differ", and whether remote unlock exists on a given model.
- Linked from the phone & tablet hub ("By brand" line) and the iPhone page. Added to `sitemap.xml`; bumped lastmod for the phone hub and iPhone page.
- Owner TODOs on the page: remote tool, payment methods, follow-up sessions, and how Samsung/Android sessions are run (talk-through only, or a screen-sharing app).
- Target keywords (CA + US): Samsung phone virus warning pop-up, Samsung Internet notifications spam, Chrome notifications virus Android, Samsung storage full, Galaxy Recycle bin, Samsung account vs Google account, forgot Samsung PIN, Smart Switch help, iPhone to Samsung switch, Samsung Easy mode for seniors, Galaxy battery stops charging at 85, Samsung Galaxy help for seniors.

### Next steps
1. Merge the pending eero (#98), Google Nest Wifi (#102), ASUS router (#110), Videotron (#90) and Microsoft 365 (#81) branches; then update the Nest Wifi link on the Google Nest camera page.
2. Owner to confirm remote tools (including on phones), payment methods, two-session wording, French support and Chromebook support, then reconcile all pages (smart-home hub payment line, phone hub two-session line).
3. Phones: Google Pixel (cross-link with iPhone and Samsung Galaxy pages). Then routers (D-Link), printers (Lexmark, Xerox), TVs (Roku, Samsung/LG/Sony; link Samsung TV page from the Galaxy page).
4. Housekeeping: bump stale home-support sitemap lastmod values (audit warnings); add Acer to HP and Lenovo related links; add ASUS to TP-Link and Netgear related links; consider an Arlo link on the Netgear page.

## 2026-12-02
- Added phone brand page `/home-support/phone-tablet-help/google-pixel/` ("Independent Help with Your Google Pixel, $100 CAD Flat"). Same layout as the iPhone and Samsung Galaxy pages: large call buttons with hours, the disclaimer (naming Google (Pixel, Android, Chrome, Google Photos), Samsung (Galaxy) and Apple (iPhone)) and the never-call-first statement at top and bottom. Six problem cards: calls that don't ring, Call Screen and spam calls, storage full, Google account sign-in, new Pixel, easier to see and use. The 7-step checklist is "Pixel not ringing when people call" (a real issue for seniors missing calls from clinics): Do Not Disturb and schedules, ring vs media volume, the Phone app's spam/Call Screen settings, checking Recents, saving important numbers as contacts and checking the blocked list, restarting (power + volume-up, because holding power alone opens the assistant), and when it's the carrier. A storage note covers Settings > Storage, Files by Google and the Google Photos Trash. Pixel-specific notes cover the single Google account, the power-button change, Call Screen ("in some countries and languages"), copying from Android/iPhone at setup, a forgotten PIN meaning a reset (Find My Device can't unlock), updates for a set number of years, and "Google will not call you". Honest limits include lock-screen bypass, the Google account check after reset, hardware, account recovery and carrier network/plan issues. 12-question FAQ (including the power button, Call Screen, 80% charging, iPhone-to-Pixel with the turn-off-iMessage tip, and a hacked-account scam question with CAFC and FTC links), price with the CAD note, hours, BC phone note, family-member/seniors note, and Service + Offer + FAQPage + Breadcrumb JSON-LD.
- Deliberately left out: model names and generations, Android version numbers, the number of update years per model, which countries get automatic Call Screen or scam-detection features, how long the Photos Trash keeps items, and adapters included in the box.
- Linked from the phone & tablet hub ("By brand" line), and from the iPhone and Samsung Galaxy pages (both already name Google in their disclaimers). Also links to the Google Nest camera page. Added to `sitemap.xml`; bumped lastmod for the phone hub, iPhone and Galaxy pages.
- Owner TODOs on the page: remote tool, payment methods, follow-up sessions, and how Pixel/Android sessions are run (talk-through only, or a screen-sharing app).
- Target keywords (CA + US): Pixel not ringing incoming calls, Pixel calls going to voicemail, Pixel Call Screen turn off / how it works (US-heavy; availability varies in Canada), Pixel spam calls, how to turn off Pixel power button, Pixel restart power button assistant, Pixel storage full, forgot Pixel PIN, new Pixel setup help, iPhone to Pixel switch, Pixel battery stops at 80, Pixel help for seniors.

### Next steps
1. Merge the pending eero (#98), Google Nest Wifi (#102), ASUS router (#110), Videotron (#90) and Microsoft 365 (#81) branches; then update the Nest Wifi link on the Google Nest camera page.
2. Owner to confirm remote tools (including on phones), payment methods, two-session wording, French support and Chromebook support, then reconcile all pages (smart-home hub payment line, phone hub two-session line).
3. Phone brand list is now complete (iPhone, Samsung Galaxy, Pixel). Next: TVs (Roku, then Samsung/LG/Sony TVs; link the Samsung TV page from the Galaxy page), routers (D-Link), printers (Lexmark, Xerox).
4. Housekeeping: bump stale home-support sitemap lastmod values (audit warnings); add Acer to HP and Lenovo related links; add ASUS to TP-Link and Netgear related links; consider an Arlo link on the Netgear page.

## 2026-12-03
- Added the first TV/streaming brand page, `/home-support/smart-tv-streaming-help/roku/` ("Independent Help with Your Roku, $100 CAD Flat"). Same layout as the phone and smart-home brand pages: large call buttons with hours, the disclaimer (naming Roku, Roku TV makers such as TCL and Hisense, Netflix, Google (YouTube, Android) and Apple (iPhone, AirPlay)) and the never-call-first statement at top and bottom. Six problem cards: remote not working, won't connect to Wi-Fi, setting up a new Roku, apps and sign-ins, no picture or sound, subscriptions and charges. The 7-step checklist is "Roku remote not working": fresh batteries, simple (point-at) remote vs paired/voice remote, power-cycle, re-pair with the button in the battery compartment, the free Roku mobile app as a spare remote, the wall power adapter, and when to stop. A dedicated warning covers fake "Roku activation fee" websites and phone numbers (setup and the Roku account are free; type roku.com/link yourself). Roku-specific notes: free Roku account needed after a reset, Roku sticks vs Roku TVs, "channels" renamed "apps" (and some apps/free channels differ between Canada and the USA), sticks needing their own power adapter, subscriptions billed through Roku vs directly, factory reset as a last resort, "Roku will not call you". Honest limits, 12-question FAQ (including the activation-fee scam with CAFC and FTC links, the optional payment method and account PIN, no signal, Roku TV vs stick), price with the CAD note, hours, BC phone note, family-member/seniors note, "we never charge activation fees", and Service + Offer + FAQPage + Breadcrumb JSON-LD.
- Deliberately left out: model names, Roku OS version numbers, exact menu paths beyond Settings > Network / System, error code meanings, which models support AirPlay, and subscription prices.
- Linked from the smart TV & streaming hub (new "By brand" line). Added to `sitemap.xml`; bumped the hub's lastmod (clears a stale-lastmod warning).
- Owner TODOs on the page: remote tool, payment methods, follow-up sessions, and how TV/Roku sessions are run (talk-through only, or a screen-sharing app on the customer's phone/computer). Note: the TV hub still says "The fee covers up to two remote sessions for the same problem" (unconfirmed; part of the existing owner reconciliation).
- Target keywords (CA + US): Roku remote not working, Roku remote pairing, Roku won't connect to Wi-Fi, Roku new router, Roku activation fee scam (US-heavy, also CA), roku.com/link help, Roku setup help for seniors, Roku no signal, Roku keeps freezing/buffering, Roku TV vs Roku stick, cancel Roku subscription, Roku captions.

### Next steps
1. Merge the pending eero (#98), Google Nest Wifi (#102), ASUS router (#110), Videotron (#90) and Microsoft 365 (#81) branches; then update the Nest Wifi link on the Google Nest camera page.
2. Owner to confirm remote tools (including phones and TVs), payment methods, two-session wording, French support and Chromebook support, then reconcile all pages (smart-home hub payment line, phone and TV hub two-session lines).
3. TVs: Samsung TV (link from the Galaxy page), then LG and Sony TVs, cross-linked with Roku. Then routers (D-Link), printers (Lexmark, Xerox). Consider a blog post "Do I have to pay to activate my Roku?".
4. Housekeeping: bump stale home-support sitemap lastmod values (audit warnings); add Acer to HP and Lenovo related links; add ASUS to TP-Link and Netgear related links; consider an Arlo link on the Netgear page.

## 2026-12-04
- Added TV brand page `/home-support/smart-tv-streaming-help/samsung-tv/` ("Independent Help with Your Samsung TV, $100 CAD Flat"). Same layout as the Roku page: large call buttons with hours, the disclaimer (naming Samsung (Samsung TV, SmartThings, Galaxy), Netflix, Google (YouTube), Apple (AirPlay, Apple TV app), Amazon (Alexa) and Roku) and the never-call-first statement at top and bottom. Six problem cards: Wi-Fi, remote, "the TV is talking", apps and sign-ins, picture and sound, inputs/"No signal". The 7-step checklist is "Samsung TV won't connect to Wi-Fi": test other devices, restart the router, a full restart by unplugging (power button = sleep), reconnect under Settings > Network, check the date/time, software update, when to stop. A dedicated section covers Voice Guide and Audio Description switched on by accident (a very common senior call). Samsung-specific notes: off means asleep, solar/USB-charged remotes, Samsung account vs app accounts, SmartThings app as a spare remote, Anynet+ input switching, Samsung TV Plus (differs CA vs US), Smart Hub reset before a full reset, no antivirus needed and "Samsung will not call you". Honest limits, 12-question FAQ (including motion smoothing, sound output/soundbar, fake Samsung support numbers with CAFC and FTC links), price with CAD note, hours, BC phone note, family-member/seniors note, and Service + Offer + FAQPage + Breadcrumb JSON-LD.
- Deliberately left out: model names and years, Tizen version numbers, exact menu paths (page says menus differ by year), remote model names, the exact pairing button combo for every remote (hedged "on many models"), AirPlay model support, and Samsung TV Plus channel lists.
- Linked from the smart TV & streaming hub ("By brand" line) and from the Samsung Galaxy page (replaced its generic TV hub link). Added to `sitemap.xml`; bumped lastmod for the TV hub and the Galaxy page. Did not link from the Roku page to avoid changing its disclaimer in three places; do that with the LG/Sony pages.
- Owner TODOs on the page: remote tool, payment methods, follow-up sessions, and how TV sessions are run.
- Target keywords (CA + US): Samsung TV won't connect to Wi-Fi, Samsung TV new router, Samsung TV talking / turn off Voice Guide (strong senior query), Samsung TV audio description off, Samsung remote not working / solar remote charging / pair Samsung remote, Samsung TV no sound, Samsung TV soap opera effect, Samsung TV no signal / keeps changing input (Anynet+), Samsung TV Plus (CA vs US differ), Samsung TV antivirus scam, Samsung TV help for seniors.

### Next steps
1. Merge the pending eero (#98), Google Nest Wifi (#102), ASUS router (#110), Videotron (#90) and Microsoft 365 (#81) branches; then update the Nest Wifi link on the Google Nest camera page.
2. Owner to confirm remote tools (including phones and TVs), payment methods, two-session wording, French support and Chromebook support, then reconcile all pages.
3. TVs: LG, then Sony TVs (Google TV), cross-linked with Roku and Samsung TV (update the Roku disclaimer when adding cross-links). Then routers (D-Link), printers (Lexmark, Xerox). Consider a blog post "Why is my TV talking to me?" (Samsung/LG/Roku audio guides).

## 2026-12-05
- Added TV brand page `/home-support/smart-tv-streaming-help/lg-tv/` ("Independent Help with Your LG TV, $100 CAD Flat"). Same layout as the Roku page: large call buttons with hours, the disclaimer (naming LG (LG TVs, webOS, Magic Remote, LG ThinQ), Roku, Netflix, Google (YouTube, Android) and Apple (iPhone, AirPlay)) and the never-call-first statement at top and bottom. Six problem cards: TV talking, Magic Remote, Wi-Fi, apps and sign-ins, picture, sound/sound bar. The 7-step checklist is "LG TV talking to you: how to turn it off" (Audio Guidance; hold-mute shortcut to the accessibility menu on many remotes; Settings > Accessibility, sometimes under General; cable box talking settings are separate; audio description is separate and also lives inside apps). A warning covers fake "LG support" search ads and TV antivirus calls. LG-specific notes: Magic Remote is a paired pointer, Quick Start+ means "off" isn't off (unplug for a minute), webOS and the LG Content Store, free channels differ CA vs US, SIMPLINK (HDMI-CEC) quirks, OLED screen-care dimming is normal, reset as last resort. Honest limits (hardware, warranty repairs, subscriptions, ISP). 12-question FAQ (talking TV, Magic Remote pairing/reset with Home + Back, pointer, Wi-Fi, Quick Start+, TruMotion soap-opera effect, Sound Out/SIMPLINK, ThinQ app/AirPlay/screen share, virus-call scam with CAFC and FTC links, LG account and user agreements, price, "are you LG support"). Service + Offer + FAQPage + Breadcrumb JSON-LD.
- Deliberately left out: model names/years, webOS version numbers, exact menu paths beyond "can differ by model", which models support AirPlay or the ThinQ remote, warranty terms, LG's own phone numbers.
- Linked from the smart TV hub ("By brand" line) and from the Roku page (Roku disclaimer now also names LG). Added to `sitemap.xml`; bumped lastmod for the hub and Roku.
- Branched from `main`, so it does not yet link the Samsung TV page from PR #126 (unmerged). Both PRs edit the same hub "By brand" line and the sitemap TV block; whichever merges second needs a small conflict fix that keeps both links and URLs.
- Owner TODOs on the page: remote tool, payment methods, follow-up sessions, and how TV sessions are run.
- Target keywords (CA + US): LG TV talking / turn off audio guidance LG (strong senior query), LG Magic Remote not working / pairing / reset, LG TV won't connect to Wi-Fi, LG TV new router, LG Quick Start+ problems, LG TV soap opera effect / TruMotion, LG TV no sound / sound bar SIMPLINK, LG ThinQ app remote, LG TV virus scam call, LG TV help for seniors. LG Channels/free apps differ CA vs US.

### Next steps
1. Merge #126 (Samsung TV) and this branch; then cross-link Samsung TV and LG TV pages (add Samsung to the LG disclaimer when linking). Still pending: eero (#98), Google Nest Wifi (#102), ASUS router (#110), Videotron (#90), Microsoft 365 (#81).
2. Owner to confirm remote tools (including phones and TVs), payment methods, two-session wording, French support and Chromebook support, then reconcile all pages.
3. TVs: Sony (Google TV), cross-linked with Roku, Samsung TV and LG TV. Then routers (D-Link), printers (Lexmark, Xerox). Blog idea: "Why is my TV talking to me?" (Samsung/LG/Roku audio guides).
4. Housekeeping: bump stale home-support sitemap lastmod values (audit warnings); add Acer to HP and Lenovo related links; add ASUS to TP-Link and Netgear related links; consider an Arlo link on the Netgear page.

## 2026-12-06
- Added TV brand page `/home-support/smart-tv-streaming-help/sony-tv/` ("Independent Help with Your Sony TV, $100 CAD Flat"). Same layout as the LG TV and Roku pages: large call buttons with hours, the disclaimer (naming Sony (Sony TVs, BRAVIA), Google (Google TV, Android TV, Chromecast, YouTube), Roku, LG, Netflix and Apple (iPhone, AirPlay)) and the never-call-first statement at top and bottom. Six problem cards: TV talking, slow/frozen/apps crashing, remote, Wi-Fi and Google account, simpler home screen, picture and sound. The 7-step checklist is different from LG's on purpose: "Sony TV slow, frozen or apps crashing" (hold power for the Restart menu, unplug two minutes, check internet, system software update, low storage and removing/disabling unused apps, clear cache for one app, don't factory reset before calling). A warning covers fake "Sony support" ads and "Google account hacked" calls. Sony-specific notes: Google TV vs Android TV (and older Sony systems), basic TV setup without a Google account, TalkBack/Screen reader and the hold-mute shortcut, low app storage, Chromecast built in / AirPlay on many newer models, BRAVIA Sync (HDMI-CEC), apps differ CA vs US. Honest limits (hardware, blinking red light, warranty, ISP, Google account recovery). 12-question FAQ (talking TV, slow/crashing, remote pairing, Google account needed?, Apps only mode, TV turns itself off (idle TV standby), Motionflow soap-opera effect, sound bar/BRAVIA Sync, casting photos, virus/hacked-account scam with CAFC and FTC links, price, "are you Sony support"). Service + Offer + FAQPage + Breadcrumb JSON-LD.
- Deliberately left out: model names/years, Google TV/Android version numbers, exact storage sizes, exact menu paths beyond "names vary", red-light blink-code meanings, which models support AirPlay, warranty terms, Sony's own phone numbers.
- Linked from the smart TV hub ("By brand" line), the LG TV page and the Roku page (both disclaimers now also name Sony). Added to `sitemap.xml`; bumped lastmod for the hub, Roku and LG.
- Branched from `main`, so it does not link the Samsung TV page from PR #126 (unmerged). Both edit the hub "By brand" line and the sitemap TV block; whichever merges second needs a small conflict fix that keeps all links and URLs.
- Owner TODOs on the page: remote tool, payment methods, follow-up sessions, and how TV sessions are run.
- Target keywords (CA + US): Sony TV talking / turn off TalkBack Sony Bravia (strong senior query), Sony TV slow / freezing / apps crashing, Sony TV storage full / low, Sony TV restart, Sony remote not working / voice remote pairing, Sony TV Google account required, Google TV basic TV mode, Google TV apps only mode, Sony TV turns off by itself, Sony Motionflow soap opera effect, BRAVIA Sync sound bar, Sony TV Chromecast/AirPlay, Sony TV virus scam call. Apps/free channels differ CA vs US.

### Next steps
1. Merge #126 (Samsung TV) and this branch; then cross-link Samsung TV with LG and Sony pages (add Samsung to their disclaimers when linking). Still pending: eero (#98), Google Nest Wifi (#102), ASUS router (#110), Videotron (#90), Microsoft 365 (#81).
2. Owner to confirm remote tools (including phones and TVs), payment methods, two-session wording, French support and Chromebook support, then reconcile all pages.
3. TV brand list is complete once #126 merges. Next: routers (D-Link), printers (Lexmark, Xerox). Blog ideas: "Why is my TV talking to me?" (Samsung/LG/Sony/Roku audio guides), "Do I have to pay to activate my Roku?".

## 2026-12-07
- Added router brand page `/home-support/wifi-router-help/d-link/` ("Independent Help with Your D-Link Router, $100 CAD Flat"). Same layout as the Linksys page: large call buttons with hours, the disclaimer (naming D-Link (including mydlink, EAGLE PRO AI and COVR), Linksys, TP-Link, Netgear, Xfinity, Spectrum, Rogers and Bell) and the never-call-first statement at top and bottom. Six problem cards: orange/amber light, new D-Link setup, weak Wi-Fi, can't get into settings, older models, two Wi-Fi networks. The 7-step checklist is "D-Link orange light or no internet" (one device vs all, check the modem first, internet-port cable, restart in order, light meanings "on many models", test with a cable, reset warning). D-Link-specific notes: the sticker/quick install card, settings at dlinkrouter.local or 192.168.0.1 "on many models", several different apps (EAGLE PRO AI, D-Link Wi-Fi, mydlink) and picking the wrong one, D-Link's public advice to retire some end-of-life models, COVR/EAGLE PRO AI mesh and mixing extenders, and double networks behind ISP boxes. Honest limits include "can't add security updates to an unsupported model". 9-question FAQ (orange light, settings page, which app, old model safety, two networks, price, scam call with CAFC/FTC links, "are you D-Link support"). Service + Offer + FAQPage + Breadcrumb JSON-LD.
- Deliberately left out: model numbers, which specific models are end-of-life, default admin passwords, D-Link's phone numbers, exact menu paths and light colours per model ("lights differ by model").
- Hub D-Link card now links to the page; Linksys page links to D-Link and names D-Link in its disclaimer. Added to `sitemap.xml`; bumped lastmod for the router hub and Linksys.
- Note: the 2026-12-06 Sony TV entry lives on the unmerged #130 branch, so this log section may need a trivial merge when both land (keep both entries).
- Owner TODOs on the page: remote tool, payment methods, follow-up sessions.
- Target keywords (CA + US): D-Link orange light / internet light orange, D-Link router no internet, dlinkrouter.local not working, D-Link router login / 192.168.0.1, EAGLE PRO AI app setup, D-Link COVR mesh help, D-Link end of life router safe, D-Link router setup help for seniors, D-Link behind Xfinity/Rogers modem double network.

### Next steps
1. Merge #126 (Samsung TV) and #130 (Sony TV); then cross-link Samsung TV with LG and Sony. Still pending: eero (#98), Google Nest Wifi (#102), ASUS router (#110), Videotron (#90), Microsoft 365 (#81). When ASUS router merges, add ASUS to the D-Link related links.
2. Owner to confirm remote tools (including phones and TVs), payment methods, two-session wording, French support and Chromebook support, then reconcile all pages.
3. Router brand list is complete once eero, Google Nest Wifi and ASUS merge (Shaw is still only on the hub). Next: printers (Lexmark, then Xerox). Blog ideas: "Why is my TV talking to me?", "Do I have to pay to activate my Roku?", "Is my old router still safe?".
4. Housekeeping: bump stale home-support sitemap lastmod values (audit warnings); add Acer to HP and Lenovo related links; add ASUS to TP-Link and Netgear related links; consider an Arlo link on the Netgear page.

## 2026-12-08
- Added printer brand page `/home-support/printer-help/lexmark/` ("Independent Help with Your Lexmark Printer, $100 CAD Flat"). Same layout as the Brother page: large call buttons with hours, the disclaimer (naming Lexmark, Brother, HP, Microsoft (Windows), Apple (Mac, iPhone, iPad) and Google (Android, Chromebook)) and the never-call-first statement at top and bottom. Six problem cards: offline, goes offline overnight, joining Wi-Fi, toner and imaging unit, older Lexmark models, new router or computer. The 7-step checklist is "Lexmark printer offline": wake it first (Hibernate), restart in order, check whether the model is cable-only, print a network setup page, same Wi-Fi, remove duplicate printer copies, drivers only from Lexmark's own site (fake printer-setup sites warning). Lexmark-specific notes: Sleep vs Hibernate and the overnight-offline fix, toner vs imaging unit (photoconductor/drum), region-specific cartridges (relevant to cross-border CA/US buyers), Return Program cartridges, Lexmark leaving home inkjets more than ten years ago (old drivers/ink), and the printer's own settings page and password. Honest limits include region-mismatched cartridges and unknown printer passwords. 9-question FAQ (including a fake printer-setup website scam question with CAFC and FTC links), price with the CAD note, hours, BC phone note, family-member/seniors note, and Service + Offer + FAQPage + Breadcrumb JSON-LD.
- Deliberately left out: model numbers and series names, cartridge part numbers and yields, exact menu paths ("names differ by model"), Lexmark's phone numbers, corporate ownership changes, and the names of Lexmark's phone apps (not verified).
- Hub gets a new Lexmark card; Brother page links to Lexmark and names Lexmark in its disclaimer. Added to `sitemap.xml`; bumped lastmod for the printer hub (clears a stale-lastmod warning) and Brother.
- Note: the 12-06 (Sony TV, #130) and 12-07 (D-Link, #132) entries live on unmerged branches, so this log section may need a trivial merge (keep all entries).
- Owner TODOs on the page: remote tool, payment methods, follow-up sessions.
- Target keywords (CA + US): Lexmark printer offline, Lexmark printer goes offline overnight / after sleep, Lexmark hibernate mode, Lexmark imaging unit low / replace imaging unit, Lexmark cartridge not recognised / unsupported region (cross-border CA/US), old Lexmark inkjet driver Windows 11 / Mac, Lexmark printer Wi-Fi setup, print from phone to Lexmark, Lexmark printer help for seniors.

### Next steps
1. Merge #126 (Samsung TV), #130 (Sony TV) and #132 (D-Link); then cross-link Samsung TV with LG and Sony. Still pending: eero (#98), Google Nest Wifi (#102), ASUS router (#110), Videotron (#90), Microsoft 365 (#81).
2. Owner to confirm remote tools (including phones and TVs), payment methods, two-session wording, French support and Chromebook support, then reconcile all pages.
3. Printers: Xerox next (cross-link with Lexmark). Then blog ideas: "Why is my TV talking to me?", "Do I have to pay to activate my Roku?", "Is my old router still safe?", "Why does my printer go offline overnight?".
4. Housekeeping: bump stale home-support sitemap lastmod values (audit warnings); add Acer to HP and Lenovo related links; add ASUS to TP-Link and Netgear related links; consider an Arlo link on the Netgear page; Brother page mentions Canon in related links but its disclaimer doesn't name Canon.

## 2026-12-09
- Added printer brand page `/home-support/printer-help/xerox/` ("Independent Help with Your Xerox Printer, $100 CAD Flat"). Same layout as the Lexmark page: large call buttons with hours, the disclaimer (naming Xerox, Lexmark, Brother, HP, Microsoft (Windows), Apple (Mac, iPhone, iPad) and Google (Android, Gmail, Chromebook)) and the never-call-first statement at top and bottom. The angle is different from Lexmark: many Xerox printers in homes are used or ex-office machines. Six problem cards: offline, used/ex-office printer, joining the home network (many office models are cable-only), drum and toner, scanning, new router or computer. The 7-step checklist is "Setting up a used or ex-office Xerox printer at home": check how it connects, print a configuration report, spot an old fixed office address, reset network settings only, find the administrator password (label/setup guide on some newer models), add it to the computer and remove offline copies, drivers only from Xerox's own site (fake setup-site warning). A short offline note covers Energy Saver mode and restart order. Xerox-specific notes: office-style menus, the printer's own web settings page, drum vs toner vs waste toner container, "metered" contract-only and region-specific cartridges, scan to email failing at home, discontinued solid ink printers. Honest limits include unknown admin passwords and former-employer locks. 10-question FAQ (with CAFC and FTC links on the fake-support question), price with the CAD note, hours, BC phone note, family-member/seniors note, Service + Offer + FAQPage + Breadcrumb JSON-LD.
- Deliberately left out: model numbers and series names, cartridge part numbers and yields, exact default passwords, exact menu paths ("differ by model"), Xerox's phone numbers, Xerox app names, and corporate ownership changes.
- Printer hub gets a new Xerox card. Lexmark page links to Xerox and names Xerox in its disclaimer. Housekeeping: Brother disclaimer now names Canon (it already linked to the Canon page). Added to `sitemap.xml`; bumped lastmod for the printer hub, Lexmark and Brother.
- Owner TODOs on the page: remote tool, payment methods, follow-up sessions.
- Target keywords (CA + US): Xerox printer offline, used Xerox printer setup at home, Xerox printer from office reset network settings, Xerox admin password default / forgot, Xerox replace drum cartridge, Xerox toner not recognised / metered toner, Xerox scan to email not working, Xerox printer Wi-Fi setup, print from phone to Xerox, Xerox printer help for seniors.

### Next steps
1. Merge #126 (Samsung TV), #130 (Sony TV) and #132 (D-Link); then cross-link Samsung TV with LG and Sony. Still pending: eero (#98), Google Nest Wifi (#102), ASUS router (#110), Videotron (#90), Microsoft 365 (#81).
2. Owner to confirm remote tools (including phones and TVs), payment methods, two-session wording, French support and Chromebook support, then reconcile all pages.
3. Printer brand list is now complete (HP, Brother, Canon, Epson, Lexmark, Xerox). Next: blog posts: "Why does my printer go offline overnight?" (links Lexmark/Xerox/Brother), "Why is my TV talking to me?", "Do I have to pay to activate my Roku?", "Is my old router still safe?".
4. Housekeeping: bump stale home-support sitemap lastmod values (audit warnings); add Acer to HP and Lenovo related links; add ASUS to TP-Link and Netgear related links; consider an Arlo link on the Netgear page.

## 2026-12-11
- Added home-user blog post `/blog/is-my-old-router-still-safe` ("Is My Old Router Still Safe? What to Check at Home", about 1,200 words, BlogPosting + Breadcrumb JSON-LD): how to find a router's age, check for end-of-support, six changes to make today (firmware, admin password, strong Wi-Fi password, WPS off, remote management off, guest network), signs it is time to replace, safe recycling and reset, a warning about "your router was hacked" scam calls, and when to ask for help. Brand names are deliberately left out, so no brand disclaimer was needed. Scam, never-call-first, CAD price, US note and hours statements included.
- Linked from a new "Is my router out of date?" card on `/home-support/wifi-router-help/`. Added to the blog index (list and JSON-LD) and `sitemap.xml`. Bumped lastmod for the blog index, the router hub and the Epson page.
- Housekeeping: Epson printer page meta description cut from 164 to under 160 characters.
- `scripts/seo_audit.py`: 0 errors (30 warnings, all pre-existing length or lastmod notes on other pages).
- Target keywords (CA + US): old router safe, router out of date, router firmware update, change router admin password, router end of life, replace old wifi router.
- Owner TODOs: none new on this page; the printer and router pages keep their existing TODOs (remote tool, payment methods, follow-up sessions).

### Next steps
1. Blog: "Why does my printer go offline overnight?" (link Lexmark, Xerox and Brother pages; avoid repeating the general offline checklist in the existing printer post), "Do I have to pay to activate my Roku?", "Why is my TV talking to me?".
2. Brand pages still open in the printer and router lists: Shaw (ISP-supplied, Canada) and a Ring/Arlo/Nest cross-link on the Netgear page.
3. Housekeeping: add Acer to HP and Lenovo related links; add ASUS to TP-Link and Netgear related links; resolve remaining stale lastmod warnings on home-support pages when those pages next change.

## 2026-12-12
- Added `/home-support/wifi-router-help/shaw/` ("Independent Help with Your Shaw Wi-Fi, $100 CAD Flat"), the Shaw page from the brand list. It is written for homes that still have a Shaw gateway or have moved to Rogers equipment, with a focus on Western Canada (BC, Alberta, Saskatchewan, Manitoba). Large call buttons with hours, six problem cards (old gateway, new box with old Wi-Fi name, password, devices that stopped after the change, slow Wi-Fi, own router), a "try it yourself first" checklist, Shaw-specific notes, what remote support cannot do, FAQ, price/CAD note, US phone note, brand disclaimer top and bottom, Service + Offer + FAQPage + Breadcrumb JSON-LD.
- Linked from the router hub ISP card and the Rogers page ("Still have a Shaw box?"); added to `sitemap.xml`; bumped lastmod for the router hub and Rogers page.
- `scripts/seo_audit.py`: 0 errors (31 pre-existing lastmod/length warnings on other pages).
- Target keywords (CA, mainly Western Canada): Shaw Wi-Fi help, Shaw gateway help, Shaw to Rogers Wi-Fi help, Shaw router password. US searches are not a target for this page.
- Owner TODO: the Shaw-specific steps (sticker location, app or account screens after the Rogers move) are from general knowledge, not a hands-on check. Confirm against a current Shaw-era gateway before promoting the page.

### Next steps
1. Blog: "Why does my printer go offline overnight?" (link Lexmark, Xerox and Brother pages; do not repeat the general offline checklist in the existing printer post), "Do I have to pay to activate my Roku?", "Why is my TV talking to me?".
2. `ring` / `arlo` / `google-nest` cross-link on the Netgear page (Smart home and cameras).
3. Housekeeping: add Acer to HP and Lenovo related links; add ASUS to TP-Link and Netgear related links; clear remaining stale lastmod warnings when those pages next change.

## 2026-12-13
- Added home-user blog post `/blog/why-does-my-printer-go-offline-overnight` ("Why Does My Printer Go Offline Overnight?", about 1,100 words, BlogPosting + Breadcrumb JSON-LD). It covers the overnight pattern: printer power-saving or Hibernate/Energy Saver modes, changing network addresses (reserved address / DHCP reservation, flagged as a remote-session job), overnight router restarts or power cuts, sleeping computers, weak signal, a three-night timer test and a morning checklist. It links to the general offline post and to the Lexmark, Xerox and Brother pages; it deliberately avoids model-specific menu paths.
- Brand disclaimer (Lexmark, Xerox, Brother, Microsoft, Apple) at top and bottom; never-call-first statement, CAD price note, US phone note and hours included.
- Wired in: blog index (list and JSON-LD), `sitemap.xml`, and a new "if it goes offline only overnight" link on the printer hub.
- `scripts/seo_audit.py`: 0 errors (31 warnings, all pre-existing).
- Target keywords (CA + US): printer offline overnight, printer goes offline at night, printer offline every morning, printer sleep mode offline, printer address changed after restart, printer reserved IP help.

### Next steps
1. Merge the open branches (#126 Samsung TV, #130 Sony TV, #132 D-Link) when the owner reviews them; keep all log entries on merge.
2. Blog: "Do I have to pay to activate my Roku?", "Why is my TV talking to me?" (Samsung/LG/Sony/Roku audio guides; link the TV brand pages).
3. Housekeeping: add Acer to HP and Lenovo related links; add ASUS to TP-Link and Netgear related links; consider an Arlo link on the Netgear page; Shaw brand page is still missing (hub only).
4. Owner TODOs still open site-wide: remote tool names for phones and TVs, French support and Chromebook support, two-session wording.

## 2026-12-14
- Added home-user blog post `/blog/why-is-my-tv-talking-to-me` ("Why Is My TV Talking to Me? How to Turn It Off", about 1,000 words, BlogPosting + Breadcrumb JSON-LD). It explains the two spoken features that cause the problem and how they differ: the menu voice (screen reader: Samsung Voice Guide, LG Audio Guidance, Sony TalkBack or Screen reader, Roku's spoken-menu setting) and audio description (a separate setting, also inside some apps). It gives six plain steps to turn them off, says a cable or satellite box has its own talking setting, explains that a talking menu is not a virus, and warns about "your TV is hacked" scam calls with CAFC and FTC links. Brand names are named in a disclaimer at top and bottom, with the never-call-first statement, CAD price note, US phone note and hours.
- Linked from the smart TV hub (new "Is your TV reading the menus out loud?" line above "By brand"), and the post links to the Samsung, LG, Sony and Roku pages. Added to the blog index (list and JSON-LD) and `sitemap.xml`. Bumped lastmod for the blog index and the smart TV hub (clears a stale-lastmod warning on the hub).
- Deliberately left out: model names and years, exact menu paths beyond "names differ by model", the Roku setting's exact name, remote button timings, and any claim about which models have the mute-hold shortcut.
- `scripts/seo_audit.py`: 0 errors (30 warnings, all pre-existing title-length or lastmod notes on other pages).
- Target keywords (CA + US): TV talking to me, TV reading menu out loud, turn off TV voice guide, Samsung Voice Guide off, LG audio guidance off, Sony TalkBack off, Roku screen reader off, TV talking help for seniors, audio description on TV.
- Owner TODOs on the page: remote tool, payment methods, follow-up sessions (same as the other TV pages).
- Note: the 12-12 (Shaw) and 12-13 (printer overnight) entries live on unmerged branches, so this section may need a trivial merge when they land (keep all entries).

### Next steps
1. Blog: "Do I have to pay to activate my Roku?" (check the Roku page's free-setup wording first so the two agree).
2. Cross-link the Samsung, LG and Sony TV pages to the new TV-talking post (one line each in the "More" area).
3. Netgear page: add a Ring/Arlo/Google Nest cross-link (smart home and cameras).
4. Housekeeping: add Acer to the HP and Lenovo related links; add ASUS to the TP-Link and Netgear related links; clear remaining stale lastmod warnings on home-support pages when those pages next change.
5. Owner TODOs still open site-wide: remote tool names for phones and TVs, French support and Chromebook support, two-session wording.

## 2026-12-15
- Added home-user blog post `/blog/do-i-have-to-pay-to-activate-my-roku` ("Do I Have to Pay to Activate My Roku? What Is Real", about 1,000 words, BlogPosting + Breadcrumb JSON-LD). It states that Roku setup and the Roku account are free, explains that adding a payment method for later purchases is not an activation fee and that a PIN blocks accidental buying, gives the real setup order (roku.com/link typed by hand, never an ad), lists signs of fake activation-fee sites, and sets out what to do after paying or letting someone connect (bank, disconnect, passwords, CAFC / ReportFraud.ftc.gov). Brand names are named in a disclaimer at top and bottom, with the never-call-first statement, CAD price note, US phone note and hours.
- Consistent with the Roku page's existing free-setup wording (the Roku page is unchanged except for one extra "Read more" link to the post).
- Linked from the blog index (list and JSON-LD) and `sitemap.xml`.
- `scripts/seo_audit.py`: 0 errors (30 warnings, all pre-existing title-length or lastmod notes on other pages).
- Target keywords (CA + US): do I have to pay to activate Roku, Roku activation fee scam, roku.com/link scam, Roku setup free, Roku PIN purchases, Roku help for seniors.
- Owner TODOs on the Roku page: remote tool, payment methods, follow-up sessions (unchanged).

### Next steps
1. Cross-link the Samsung, LG and Sony TV pages to the TV-talking post (one line each in the "More" area).
2. Netgear page: add a Ring/Arlo/Google Nest cross-link (smart home and cameras).
3. Blog ideas: "Why does my printer go offline overnight?" (link Lexmark, Xerox and Brother pages; avoid repeating the general offline checklist in the existing printer post); "Why is my Wi-Fi slow upstairs?" already exists, so consider a mesh-vs-extender explainer linking the extender page.
4. Housekeeping: add Acer to the HP and Lenovo related links; add ASUS to the TP-Link and Netgear related links; clear remaining stale lastmod warnings on home-support pages when those pages next change.
5. Owner TODOs still open site-wide: remote tool names for phones and TVs, French support and Chromebook support, two-session wording.

## 2026-12-16
- Added home-user blog post `/blog/extender-or-mesh-which-do-you-need` ("Wi-Fi Extender or Mesh? Which One Your Home Needs", about 1,100 words, BlogPosting + Breadcrumb JSON-LD). It explains in plain words what an extender does (repeats the signal, often cuts speed, belongs halfway, not in the weak room) versus a mesh system (one network name, units share the load, placement and wired links matter), gives a simple chooser, a three-spot speed test to run before buying, common money-wasting mistakes, and the honest limits (cannot fix the internet plan or provider faults). Brand-neutral: no brand names, so no brand disclaimer was needed; it carries the never-call-first statement, CAD price note, US phone note and hours.
- Linked from the blog index (list and JSON-LD), the Wi-Fi extender setup page (one line under the "Try this first" checklist) and `sitemap.xml`. Bumped lastmod on the blog index and the extender page.
- `scripts/seo_audit.py`: 0 errors.
- Target keywords (CA + US): wifi extender or mesh, do I need a mesh wifi system, wifi extender vs mesh, weak wifi upstairs, wifi dead spot test.
- Skipped this run: the Shaw brand page and the "Why does my printer go offline overnight?" post exist only on unmerged branches (`seo/home-2026-12-12`, `seo/home-2026-12-13`), so re-creating them here would conflict. Merge those first, then continue.

### Next steps
1. Once the Shaw (12-12) and printer-overnight (12-13) PRs land, cross-link the Shaw page from the router page's ISP list if it is not already there.
2. Cross-link the Samsung, LG and Sony TV pages to the TV-talking post (one line each in the "More" area).
3. Netgear page: add a Ring/Arlo/Google Nest cross-link (smart home and cameras).
4. Housekeeping: add Acer to the HP and Lenovo related links; add ASUS to the TP-Link and Netgear related links.
5. Owner TODOs still open site-wide: remote tool names for phones and TVs, French support and Chromebook support, two-session wording.

## 2026-12-17
- Added home-user blog post `/blog/how-to-move-everything-to-a-new-android-phone` ("How to Move Everything to a New Android Phone", about 970 words, BlogPosting + Breadcrumb JSON-LD). It covers three plain routes: Samsung Smart Switch (Galaxy, Android or iPhone sources), the copy-during-setup option on a Google Pixel, and a Google account backup restore (15 GB free shared across Gmail, Drive and Photos, so copy large photo libraries first). It adds a "what to check after the move" list (two-factor apps do not always move), common snags (iMessage off before leaving an iPhone, iCloud-only photos do not move), honest limits (we cannot reset Google accounts; damaged phones need a repair shop), and when to ask for help. Brand names (Samsung, Google) are named in a disclaimer at top and bottom, with the never-call-first statement, CAD price note, US phone note and hours.
- Linked from the Samsung Galaxy and Google Pixel pages (one sentence each, after the iPhone guide link), from the blog index (list and JSON-LD) and `sitemap.xml`.
- The Android post is the companion to the iPhone guide, so the Android-to-iPhone case is covered in both directions.
- `scripts/seo_audit.py`: 0 errors. The new page gives no warnings.
- Target keywords (CA + US): move to new Android phone, Samsung Smart Switch help, Google Pixel setup help, transfer photos to new Android phone, Google backup restore help.
- Still on unmerged branches, so not re-created here: the Shaw (Canada) router page (`seo/home-2026-12-12`) and the "Why does my printer go offline overnight?" post (`seo/home-2026-12-13`). Merge those first, then cross-link.
- Owner TODO on the new page: remote tool for Android phones and accepted payment methods (same as the other phone pages).

### Next steps
1. Once the Shaw (12-12) and printer-overnight (12-13) PRs land, cross-link the Shaw page from the router page's ISP list if it is not already there.
2. Netgear page: add a Ring/Arlo/Google Nest cross-link (smart home and cameras).
3. Cross-link the Samsung, LG and Sony TV pages to the TV-talking post (one line each in the "More" area), if not done yet.
4. Housekeeping: add Acer to the HP and Lenovo related links; add ASUS to the TP-Link and Netgear related links.
5. Owner TODOs still open site-wide: remote tool names for phones and TVs, French support and Chromebook support, two-session wording.

## 2026-12-18
- Cross-linked the Samsung, LG and Sony TV pages to the TV-talking post `/blog/why-is-my-tv-talking-to-me` with one line each in the "More" paragraph under the scam area. Bumped their `sitemap.xml` lastmod values to 2026-12-18.
- `scripts/seo_audit.py`: 0 errors (warnings down from 122 to 119, from the lastmod bumps).
- Target keywords (CA + US): TV talking to me, Samsung/LG/Sony TV voice guide off, TV reading menus out loud.
- No new owner TODOs; the existing TV TODOs (remote tool, payment methods, follow-up sessions) are unchanged.
- Housekeeping finding: several home-support branches are still unmerged, so their pages are missing from `main`. These include the Xfinity page (`seo/home-2026-10-23`/`10-24`), the Netgear page (`10-28`/`10-29`), the Brother-related printer hub change (`10-31`), the Wi-Fi slow upstairs post and extender link (`11-07`/`11-08`), the old-router post (`12-10`), the Shaw page (`12-12`), the printer-overnight post (`12-13`), the remote-tools reconciliation (`12-09-remote-tools`) and the Android phone pages (`12-17`). Future runs should not recreate these pages. The owner should merge them, in order, before more brand pages are added.

### Next steps
1. Owner to merge the unmerged home-support branches listed above (the oldest first), resolving the log and sitemap conflicts by keeping all entries and URLs.
2. Once the Netgear page lands, add a Ring / Arlo / Google Nest cross-link on it (smart home and cameras).
3. Once the Shaw page lands, link it from the router hub's ISP list if not already there.
4. Housekeeping: add Acer to the HP and Lenovo related links; add ASUS to the TP-Link and Netgear related links.
5. Owner TODOs still open site-wide: remote tool names for phones and TVs, French support and Chromebook support, two-session wording.

## 2026-12-19
- Housekeeping, focused on internal links between brand pages (no new URLs):
  - `/home-support/wifi-router-help/netgear/`: new "Have a different router?" paragraph (TP-Link, ASUS, Linksys, Eero), a cross-link to the smart home cameras and doorbells hub, and a link to the extender-or-mesh post. Placed between the "What remote support cannot do" panel and the FAQ.
  - `/home-support/wifi-router-help/tp-link/`: "Have a different router?" line (Netgear, ASUS, Eero).
  - `/home-support/computer-help/hp/` and `/home-support/computer-help/lenovo/`: "Using an ASUS or an Acer?" line, so both brand pages link to the ASUS and Acer computer pages.
  - Bumped `sitemap.xml` lastmod to 2026-12-19 for these four pages.
- Target keywords (CA + US): Netgear router help, TP-Link help, HP laptop help, Lenovo laptop help (internal-link support only; no new keyword pages).
- `scripts/seo_audit.py`: 0 errors (warnings down from 119 to 115, from the lastmod bumps).
- Still unmerged on other branches (not recreated here): Shaw page (`seo/home-2026-12-12`) and printer-overnight post (`seo/home-2026-12-13`), plus the earlier branches listed on 2026-12-18.
- No new owner TODOs. Existing TODOs (remote tool names on phone/TV pages, French and Chromebook support, two-session wording) are unchanged.

### Next steps
1. Owner to merge the unmerged home-support branches, oldest first, keeping all log entries and sitemap URLs.
2. Once the Shaw page lands, link it from the router hub's ISP list if not already there.
3. Blog idea: "Why does my printer go offline overnight?" once the 12-13 branch lands (avoid repeating the general offline checklist in the existing printer post).
4. Add a Ring / Arlo / Google Nest cross-link on the TP-Link and Eero router pages if those pages gain a cameras section.

## 2026-12-20
- Added `/home-support/data-recovery/` ("Deleted Files and Lost Photos: Help Finding Them", title "Deleted Files and Lost Photos Help | $100 CAD", 45 chars; meta description 150 chars). This is the data-recovery basics item from the priority list, and no page on `main` or on an open PR covered it.
- Page content: large call buttons with hours; a "do this first" checklist (stop saving to the drive, check Recycle Bin or Trash, cloud photo libraries such as iCloud Recently Deleted and Google Photos Trash, Windows Previous Versions and Time Machine, no recovery software from ads); six problem cards; an honest limits list (physical drive failure needs a recovery lab, no guarantees, no passcode or encryption bypass); a FAQ that warns about recovery-fee calls, with CAFC and FTC reporting; price with the CAD note and no-fix-no-charge; family-member note; brand disclaimer (Microsoft, Apple, Google) at top and bottom; never-call-first statement; Service + Offer + FAQPage + Breadcrumb JSON-LD.
- Internal links: one line on the hub services paragraph, one line on `/home-support/computer-help/` and one on `/home-support/virus-removal/`. Added the URL to `sitemap.xml`.
- Checked on `main`: the three original pages (hub, printer help, Wi-Fi router help) already read "Canada and the USA" with the CAD price note, hours and phone note, so no conversion work was needed this run.
- Not touched: the Shaw page, the printer-overnight post and the Android phone pages. They are on open PRs (#144, #146, #156), so they were not recreated.
- `scripts/seo_audit.py`: 0 errors (116 warnings, all pre-existing lastmod or title notes on other pages).
- Target keywords (CA + US): deleted photos recovery, recover deleted files Windows, recover deleted photos iPhone, Recycle Bin recovery, lost photos help for seniors, data recovery lab (honest referral).
- Owner TODOs on the new page (HTML comments): confirm the remote tool used for this service, and confirm whether the $100 CAD fee covers any follow-up sessions for file recovery.

### Next steps
1. Owner to merge the open home-support PRs (#138, #140, #144, #146, #156), oldest first, keeping all log entries and sitemap URLs.
2. Blog post: "What to do if you accidentally emptied the Recycle Bin" (links to the new data-recovery page; avoid overlap with the existing scam and router posts).
3. Once the Shaw page lands, link it from the router hub's ISP list if not already there.
4. Housekeeping: add a data-recovery link to the phone and iPhone pages (photos vanished after a phone move) once they are on `main`.
5. Owner TODOs still open site-wide: remote tool names for phones and TVs, French support and Chromebook support, two-session wording.

## 2026-12-21
- Added home-user blog post `/blog/why-is-my-computer-suddenly-slow` ("Why Is My Computer Suddenly Slow? Simple Checks", about 1,300 words, BlogPosting + Breadcrumb JSON-LD). Six checks in order: full restart, pending updates, drive nearly full (about 80 percent), start-up programs, the program using the most power (Task Manager / Activity Monitor), and the browser (tabs, extensions). It also covers warning signs (pop-ups and "speed-up" callers as scams), when an upgrade (SSD, memory) is worth asking about, and what a remote session can and cannot do. Covers the services list item "slow computers".
- Brand notice: the post names Microsoft Windows and Apple Mac, so the disclaimer sits at top and bottom. It carries the never-call-first statement, the $100 CAD note, the US price and phone notes, and the hours.
- Linked from the blog index (new card at the top of the list and JSON-LD), from `/home-support/computer-help/` (one line under the brand links), and in `sitemap.xml`. Bumped the computer-help sitemap lastmod to 2026-12-21.
- `scripts/seo_audit.py`: 0 errors (115 warnings, all pre-existing lastmod or title notes on other pages).
- Target keywords (CA + US): computer suddenly slow, why is my computer so slow, computer running slow fix, slow laptop help, slow computer help for seniors, remote computer help slow.
- Not recreated this run: data recovery page (on open PR branch `seo/home-2026-12-20`), Shaw ISP page (`seo/home-2026-12-12`), printer-overnight post (`seo/home-2026-12-13`). Those pages stay out of `main` until their PRs land, so this post does not link to them.
- Owner TODOs: none new. The post names no remote tool, so the open site-wide TODOs (remote tool names, payment methods, follow-up sessions) do not apply here.

### Next steps
1. Owner to merge the open home-support PRs, oldest first, keeping all log entries and sitemap URLs.
2. Once the data-recovery page is on `main`, write "What to do if you accidentally emptied the Recycle Bin" and link it to that page (avoid repeating its checklist).
3. Once the Shaw page lands, link it from the router hub's ISP list if not already there.
4. Housekeeping: clear the stale lastmod warnings on the computer-help brand pages when they next change.

## 2026-12-22
- Audited the backlog against `main` first. Priority items 1–6 already have pages on `main` (hub, printer, Wi-Fi, seniors, computer, virus, email, phone, TV, extender, smart home, all listed brand pages, and the existing blog posts). The remaining gaps are either on unmerged PR branches (Shaw page, printer-overnight post, data recovery page, Android phone page, remote-tools reconciliation), which this run does not recreate, or duplicates of existing content.
- Added blog post `/blog/why-does-my-wifi-keep-dropping` ("Why Does My Wi-Fi Keep Dropping? Simple Checks", about 1,100 words, BlogPosting + Breadcrumb JSON-LD). Nine checks in order: restart the device, forget and rejoin the network, restart router and modem, test with a cable if available, check the internet line (lights and outage notices, which the internet company must fix), keep the router cool, reduce interference, router firmware, device Wi-Fi software. It covers warning signs (booster/speed-up pop-ups, remote-access callers, gift-card payment requests) and what a remote session cannot do.
- Brand-neutral copy: no brand names, so no brand disclaimer is needed. The post carries the never-call-first statement, the $100 CAD note, the US price and phone notes, the hours, and the CAFC and FTC reporting links.
- Linked from the Wi-Fi & router hub ("Weak or slow Wi-Fi" card), from the "slow upstairs" post, from the blog index (new top card and JSON-LD), and added to `sitemap.xml`.
- Target keywords (CA + US): Wi-Fi keeps dropping, Wi-Fi keeps disconnecting, internet keeps dropping, Wi-Fi cuts out, drops in the evening.
- `scripts/seo_audit.py`: 0 errors.
- Owner TODOs: the post keeps the existing `TODO owner: confirm remote tool used and accepted payment methods` comment, the same open item as the other posts. No new TODOs.

### Next steps
1. Owner to merge the open home-support PRs, oldest first, keeping all log entries and sitemap URLs.
2. Once the data-recovery page is on `main`, write "What to do if you accidentally emptied the Recycle Bin" and link it there.
3. Once the Shaw page lands, link it from the router hub's ISP list if not already there.
4. Possible next blog topic that does not duplicate existing posts: "Why does my Wi-Fi slow down only in the evening?" (link to the drops post and the router pages).

## 2026-12-23
- Audited the backlog against `main`. Priority items 1–6 are on `main`. Data recovery has no page on `main` (it sits on the open `seo/home-2026-12-20` PR, which is based on an old `main`), so this run took the next item from the 12-22 list instead: a blog post for data recovery basics that does not depend on that page.
- Added blog post `/blog/what-to-do-if-you-emptied-the-recycle-bin` ("I Emptied the Recycle Bin by Mistake? What to Do Next", about 1,270 words, BlogPosting + Breadcrumb JSON-LD). Steps in order: stop using the drive, check the Recycle Bin, Trash, Photos "Recently Deleted" and cloud trash, check File History or Time Machine, then careful use of recovery programs (maker's own site only, run from a different drive). It covers why recovery sometimes fails, the signs of a failing drive (stop, and use a specialist lab), and "recovery" scam calls.
- Brand notice: the post names Microsoft (Windows, OneDrive), Apple (Mac, iPhone, iCloud) and Google (Google Drive). The disclaimer sits at top and bottom. It carries the never-call-first statement, the $100 CAD note, the US price and phone notes, the hours and the Pacific Time wording.
- Linked from the blog index (new top card and JSON-LD), from `/home-support/computer-help/` (one line under the slow-computer link), and in `sitemap.xml`. Bumped lastmod for the blog index and the computer-help hub.
- Target keywords (CA + US): emptied recycle bin by mistake, recover deleted files Windows, undo empty recycle bin, recover deleted files Mac Trash, recover deleted photos iPhone, deleted file recovery help, remote computer help deleted files.
- `scripts/seo_audit.py`: 0 errors.
- Owner TODO (in the post as an HTML comment): confirm the scope of recovery checks included in the $100 CAD remote session and whether any recovery work is charged separately. This is not a confirmed fact.

### Next steps
1. Owner to merge the open home-support PRs, oldest first, keeping all log entries and sitemap URLs. The data-recovery PR branch (`seo/home-2026-12-20`) is out of date with `main`: rebase it, rather than merging, before it lands.
2. Once the data-recovery page is on `main`, link it from the new Recycle Bin post (Step 4 and the closing "Deleted something" paragraph).
3. Once the Shaw page lands, link it from the router hub's ISP list if not already there.
4. Blog idea that does not repeat the existing posts: "Why does my Wi-Fi slow down only in the evening?" (link the drops post and the router pages).

## 2026-12-24
- Audited the backlog against `main`. Priority items 1–6 are on `main`, and the open-PR items (Shaw page, data recovery, printer-overnight post, Android phone page) were left alone. The service list still had no dedicated page for backups, which is part of "Computers and software" and was only mentioned inside other pages.
- Added `/home-support/backup-help/` ("Remote Backup Help for Home Computers and Phones", title "Backup Help for Home Computers and Phones | $100 CAD"). Covers setting up automatic backups (File History or cloud on Windows, Time Machine on Mac, iCloud on iPhone, Backup on Android), a "Check your backup today" checklist with a one-file restore test, a second-copy habit, the limits of recovery, ransomware and "backup cleaner" pop-up warnings, and FAQ. Written in plain words for a non-technical reader.
- Brand notice: names Microsoft (Windows, OneDrive), Apple (Mac, iPhone, iCloud, Time Machine) and Google (Android, Google Photos, Google Drive). Disclaimer sits at top and bottom. Carries the never-call-first statement, $100 CAD note, US price and phone notes, hours with Pacific Time wording, and Service + Offer + FAQPage + Breadcrumb JSON-LD.
- Linked from the hub's computer card, the computer-help "Backups" card, and `sitemap.xml`. Bumped lastmod for the computer-help and hub entries.
- Target keywords (CA + US): backup help for seniors, how to back up my computer, Windows backup help, Mac Time Machine help, iPhone backup help, remote backup setup, photos backup help.
- Owner answers (follow-up on this PR): remote tools are Quick Assist, AnyDesk and LogMeIn, now stated on the page in the same wording as the email page. Whether backup setup is covered by the $100 CAD session "depends on the requirements", so the page says that and does not promise inclusion. No open TODOs remain on this page.
- `scripts/seo_audit.py`: 0 errors.

### Next steps
1. Owner to merge the open home-support PRs, oldest first, keeping all log entries and sitemap URLs.
2. Once the data-recovery page is on `main`, link it from the backup page's limits list and from the Recycle Bin post.
3. Add `/home-support/backup-help/` to the footer lists on the hub and computer-help once the owner confirms the remote-tool and backup-fee questions.
4. Blog idea that does not repeat existing posts: "Why does my Wi-Fi slow down only in the evening?" (link the drops post and the router pages).

## 2026-12-25
- Audited the backlog against `main`. Priority items 1–6 are on `main`. The open-PR items (Shaw ISP page, data recovery page, printer-overnight post, Android phone page) were left alone. The next item on the 12-22 and 12-24 lists was an evening Wi-Fi post, which had no page on `main`.
- Added blog post `/blog/why-is-my-wifi-slow-in-the-evening` ("Why Is My Wi-Fi Slow in the Evening? Simple Checks", about 1,300 words, BlogPosting + Breadcrumb JSON-LD). Eight steps in order: compare a morning and evening speed test, test with a cable, find what is using the connection (downloads, backups, updates), restart the router and modem once, 5 GHz for close devices, check for crowded nearby networks (channel setting, automatic first), check the internet plan and the line, check the router's age and software. It covers warning signs ("speed booster" pop-ups, remote-access callers, gift-card requests) and what a remote session cannot do.
- Brand-neutral copy: no brand names, so no brand disclaimer is needed. The post carries the never-call-first statement, the $100 CAD note, the US price and phone notes, the hours and the Pacific Time wording.
- Linked from the blog index (new card above the drops card, plus JSON-LD), from the drops post ("Check 7" follow-on sentence), from the Wi-Fi & router hub's "Weak or slow Wi-Fi" card, and added to `sitemap.xml`.
- Target keywords (CA + US): Wi-Fi slow at night, internet slow in the evening, Wi-Fi slow after dinner, why is my internet slow at night, evening internet speed, neighbours' Wi-Fi slow down.
- `scripts/seo_audit.py`: 0 errors, 119 warnings (no new warnings).
- Owner TODO (HTML comment in the post): confirm the remote tool used and accepted payment methods, the same open item as the other home-support posts. No new TODOs.

### Next steps
1. Owner to merge the open home-support PRs, oldest first, keeping all log entries and sitemap URLs.
2. Once the data-recovery page is on `main`, link it from the Recycle Bin post and the backup page's limits list.
3. Once the Shaw page lands, link it from the router hub's ISP list if not already there.
4. Once the printer-overnight post lands, cross-link it from the printer hub and the offline post (avoid repeating its checklist).

## 2026-12-26
- Checked the backlog first. Priority items 1–6 are on `main` (hub, printer, Wi-Fi, seniors, computer, virus, email, phone/TV/extender/camera, brand pages, most blog posts). Open unmerged home-support branches already cover: Shaw Wi-Fi page, data recovery page, Android phone and Samsung/Pixel pages, printer-overnight post, evening Wi-Fi post and a backup/router-safety set. I did not repeat any of them. The iPhone page already covers iPad, so no separate iPad page was added.
- Gap found: Wi-Fi parental controls is in the service list but had no answer page. Added `/blog/how-to-set-up-wifi-parental-controls` ("Wi-Fi Parental Controls at Home: Simple Setup"). It explains the three places the settings can live (device, internet company account, router), which to pick, a five-step setup, gaps to watch (mobile data bypasses Wi-Fi rules, guest networks, browsers/VPNs, settings lost on router replacement), and a warning about calls and pop-ups claiming to be from the internet company.
- Brand notice: names Apple, Google and Microsoft (Screen Time, Family Link, Family Safety) and carries the disclaimer at top and bottom. Internet companies are named only generically ("your internet company"). Never-call-first statement, $100 CAD note, US price and phone notes, hours with Pacific Time wording and the Canada and US footer all carried over from the Wi-Fi-upstairs post.
- Linked from the blog index (top of list), the Wi-Fi & router hub (after the slow-Wi-Fi paragraph) and `sitemap.xml`.
- No city pages, no PR-backlog files and no `main` changes were touched beyond the three link edits above.
- Target keywords (CA + US): Wi-Fi parental controls, how to set up parental controls on Wi-Fi, pause internet at bedtime, block websites home router, Screen Time / Family Link help.
- `scripts/seo_audit.py`: 0 errors.
- Owner confirmed 2026-12-26: setting up parental controls is included in the flat $100 CAD remote session. The page now says so. No TODO remains.

### Next steps
1. Owner to merge the open home-support PRs, oldest first (`seo/home-2026-10-07-no-fix`, `remote-tools`, then the 12-10 to 12-25 branches), keeping all log entries and sitemap URLs. Expect a `sitemap.xml` conflict; keep every URL.
2. Once the Shaw and Samsung/Pixel pages are on `main`, link them from the phone and Wi-Fi hubs.
3. Once the data-recovery page is on `main`, link it from the backup page and the Recycle Bin post.
4. Blog idea that does not repeat existing posts: "Why does my computer restart by itself?" (link virus and slow-computer pages; include a Windows update check and a power-supply caution for laptops).

## 2026-12-27
- Priority items 1–6 are on `main` or in open PRs (Shaw, data recovery, Android phone, printer-overnight, evening Wi-Fi), so this run took the next blog idea from the 12-26 list and repeated none of them.
- Added `/blog/why-does-my-computer-restart-by-itself` ("Why Does My Computer Restart by Itself? Simple Checks", BlogPosting + Breadcrumb JSON-LD). It starts from what the reader saw before the restart, then covers updates and active hours, heat, power, recent changes, and Reliability history or the Mac problem report. It includes safety advice (swollen battery, burning smell, never open a power supply) and says which cases need a local repair shop instead of a remote session.
- Sources checked by search: Apple's article on Macs that restarted because of a problem (linked from the post). Windows menu names come from search results and general knowledge, not a live check on a Windows PC; the post says wording can differ.
- Brand notice (Microsoft, Apple) at top and bottom. Carries the never-call-first statement, $100 CAD, no-fix-no-charge, US price and phone notes, and hours.
- Linked from the computer-help hub, the slow-computer post and the blog index (list and JSON-LD). Added to `sitemap.xml`; bumped lastmod for those three pages.
- Target keywords (CA + US): why does my computer restart by itself, computer keeps restarting, laptop restarts on its own, PC randomly restarts, Mac restarted because of a problem.
- `scripts/seo_audit.py`: 0 errors. No new owner TODOs.

### Next steps
1. Owner to merge or close the open home-support PRs, oldest first, keeping all log entries and sitemap URLs.
2. Once the data-recovery page is on `main`, link it from the backup page, the Recycle Bin post and this post.
3. Blog idea that does not repeat existing posts: "Why is there no sound on my computer?" (check open PRs first).
4. The iPhone and printer-offline posts were retitled on 2026-12-26; leave those titles alone until late January 2027.

## 2026-12-28
- Priority items 1–6 are on `main` or in open PRs, so this run took the blog idea from the 12-27 list. No branch that could be compared with `main` touches a sound page, and no page on `main` answered this for computers.
- Added `/blog/why-is-there-no-sound-on-my-computer` ("Why Is There No Sound on My Computer? Simple Checks", BlogPosting + Breadcrumb JSON-LD). It first separates one silent program from a silent computer, then covers mute, the wrong output device, restart, the Get Help audio troubleshooter, updates and drivers. It also has a microphone section for calls, a headphone test for a broken speaker, a warning about "driver updater" downloads, and what needs a repair shop.
- Sources: search summaries of Microsoft's "Fix sound or audio problems in Windows" and Apple's "If you can't hear sound from your Mac speakers" (both linked in the post). The microphone, browser-tab and keyboard steps are from general knowledge. No menu names were checked on a live Windows PC or Mac; the post says wording can differ.
- Brand notice (Microsoft, Apple) at top and bottom. Carries the never-call-first statement, $100 CAD, no charge if not fixed, US price and phone notes, and hours.
- Linked from the computer-help hub and the blog index (list and JSON-LD). Added to `sitemap.xml`; bumped lastmod for those two pages.
- Target keywords (CA + US): why is there no sound on my computer, no sound on laptop, computer speakers not working, no sound Windows 11, no sound on Mac, microphone not working on calls.
- `scripts/seo_audit.py`: 0 errors. No new owner TODOs.

### Next steps
1. Owner to merge or close the open home-support PRs, oldest first, keeping all log entries and sitemap URLs.
2. Once the data-recovery page is on `main`, link it from the backup page, the Recycle Bin post and the restart post.
3. Blog idea that does not repeat existing posts: "Why won't my computer connect to my Bluetooth headphones or speaker?" (link this post; check open PRs first).
4. Leave the iPhone and printer-offline post titles alone until late January 2027.

## 2026-12-29
- Priority items 1–6 are on `main` or in open PRs. New computer setup and data transfer is on the services list but only had one card on the computer-help hub, so this run gave it a page. No open PR title covers it, and people often have new computers to set up after the holidays.
- Added `/home-support/computer-help/new-computer-setup/` ("New Computer Setup and File Transfer Help", Service + Offer + FAQPage + Breadcrumb JSON-LD). Covers a checklist for the old computer, four ways to move files (PC to PC by drive or cloud, Mac to Mac, PC to Mac), Windows 10 choices, honest limits, erasing the old computer, and six FAQs.
- Sources: search summaries of Microsoft and Apple support pages (the pages themselves could not be opened from this session). Two facts older guides get wrong: Microsoft has retired its direct PC-to-PC transfer feature, and home-user Windows 10 Extended Security Updates now run to October 12, 2027. Recheck both when this page is next edited. File Explorer steps are from general knowledge, not a live check.
- Brand notice (Microsoft, Apple) at top and bottom. Carries the never-call-first statement, $100 CAD, no charge if not fixed, US price and phone notes, and hours.
- Linked from the home-support hub, the computer-help hub, backup help, and the Dell, HP and Lenovo pages. Added to `sitemap.xml`; bumped lastmod for those six pages.
- Target keywords (CA + US): new computer setup help, help setting up new laptop, transfer files to new computer, move files from old PC to new PC, PC to Mac transfer help, new computer setup for seniors.
- `scripts/seo_audit.py`: 0 errors.
- Owner TODO: confirm whether a transfer that runs longer than one sitting is covered by the single $100 CAD session. The page does not promise it.

### Next steps
1. Owner to merge or close the open home-support PRs, oldest first, keeping all log entries and sitemap URLs.
2. Link the new page from the Mac, ASUS, Acer and Surface pages when they are next edited.
3. Blog idea: "Why won't my computer connect to my Bluetooth headphones or speaker?" (link the no-sound post once PR 189 lands).
4. Leave the iPhone and printer-offline post titles alone until late January 2027.

## 2026-12-29 (owner request: remote tools FAQ)
- Added two FAQs to the home-support hub, visible and in the FAQPage JSON-LD: "What remote tools do you use?" (Quick Assist, AnyDesk or LogMeIn, as the owner confirmed on 2026-12-22) and "What if you cannot fix my problem?" (no charge if it can't be fixed remotely).
- These two questions came from PRs #3 and #138. The owner asked to close both, plus #140 (duplicate of the live old-router post), without merging. Do not reuse those branches: their tool lists are out of date.
- PRs #144, #146, #156, #162, #180, #189, #190 and #192 are merged, so the "merge open home-support PRs" step in earlier entries is done.

## 2026-12-30
- Priority items 1–6 are on `main`, so this run took the blog idea from the 12-28 and 12-29 lists. No page answered it.
- Added `/blog/bluetooth-headphones-wont-connect-to-computer` ("Bluetooth Headphones Won't Connect to Computer? Simple Checks", BlogPosting + Breadcrumb JSON-LD). Covers headphones still connected to a phone, charging, Bluetooth missing or off, pairing mode, removing and re-pairing, choosing the sound output, poor call quality, dropouts, and testing with another device. Cautions for hearing aids, medical devices that rely on a phone's Bluetooth, and wireless mice.
- Sources: search summaries of Microsoft's "Fix Bluetooth problems in Windows" and Apple's Mac accessory and AirPods pages. Pages were not opened and no steps were checked on a live PC or Mac. The phone-conflict, call-quality, dropout and hearing-aid advice is general knowledge.
- Brand notice (Microsoft, Apple) at top and bottom, plus the never-call-first statement, $100 CAD, no charge if not fixed, and US price and phone notes.
- **Hours:** this post says "8 am – 8 pm Pacific Time (Vancouver time)" and leaves out the other time zones on purpose. BC stopped changing its clocks in 2026, so the usual equivalents are one hour late from November to March (see "Owner decision" below).
- Linked from the computer-help hub, the no-sound post and the blog index (list and JSON-LD). Added to `sitemap.xml`; bumped lastmod for those three pages.
- Target keywords (CA + US): Bluetooth headphones won't connect to computer, headphones not connecting to laptop, pair Bluetooth headphones Windows 11, connect wireless headphones to Mac, Bluetooth speaker won't connect to laptop.
- `scripts/seo_audit.py`: 0 errors.

### Owner decision
- **Winter hours in other time zones.** If Clearpine works 8 am – 8 pm on BC clocks, then from November to March that is 7 am – 7 pm in Seattle and Los Angeles, 8 am – 8 pm Mountain, 9 am – 9 pm Central, 10 am – 10 pm Eastern and 11 am – 11 pm Atlantic. Existing home-support pages still show the summer equivalents. They were not changed because the published hours are owner-set. `seo/cities-log.md` raises the same question. Source: https://news.gov.bc.ca/releases/2026AG0013-000209

### Next steps
1. Once the owner decides on winter hours, update every home-support page in one pass (the wording is nearly identical across them).
2. Link the new computer setup page from the Mac, ASUS, Acer and Surface pages.
3. Blog idea: "Why won't my computer turn on?" (safe checks first; be clear that many causes need a local repair shop).
4. Leave the iPhone and printer-offline post titles alone until late January 2027.

## 2026-12-31
- Priority items 1–6 are on `main`. Chose a Gmail post over the "computer won't turn on" idea: email is a core service with no Gmail article, and this problem can be fixed remotely (a dead computer usually can't).
- Added `/blog/gmail-storage-full` ("Gmail Storage Full and Not Getting Email? How to Fix It", BlogPosting + Breadcrumb JSON-LD). Covers fake storage warnings, storage shared with Drive and Photos, the risk of deleting synced photos, four ways to make room, bounced mail, and Google One as an option.
- Sources: search summaries of Google's Gmail, Google One and Photos help pages, and May 2026 press reports on the 5 GB limit for some new accounts. support.google.com is blocked in this session, so no page was opened and no step was checked on a live account.
- Brand notice (Google) at top and bottom, never-call-first statement, $100 CAD, no charge if not fixed, US price and phone notes. Hours say "Pacific Time (Vancouver time)" only, as in the 12-30 post (PR #196), while the winter-hours question is open.
- Linked from the email-help page, the OneDrive storage post and the blog index (list and JSON-LD). Added to `sitemap.xml`; bumped lastmod for those three pages.
- Target keywords (CA + US): Gmail storage full, Gmail not receiving emails storage full, Google storage full but nothing in Gmail, free up Gmail space, Google storage full email scam.
- `scripts/seo_audit.py`: 0 errors.

### Next steps
1. Owner decision still open: winter hours in other time zones (details in PR #196).
2. Merge PR #196 as well; keep both sets of blog index, sitemap and log entries.
3. Blog ideas: "iCloud storage is full: real message or scam?", "Yahoo Mail not working", "Why won't my computer turn on?".
4. Link the new computer setup page from the Mac, ASUS, Acer and Surface pages.
5. Leave the iPhone and printer-offline post titles alone until late January 2027.

## 2026-12-31 (owner decision: winter hours)
- The owner replied "yes" to the winter-hours question. Read as: show winter hours for other time zones. Updated the visible hours on 75 home-support pages and home-user posts. JSON-LD hours are unchanged.
- Standard wording for new pages: "Monday – Friday, 8 am – 8 pm Pacific Time (Vancouver time). Winter hours elsewhere: US Pacific 7 am – 7 pm; US Mountain 8 am – 8 pm; Alberta, Saskatchewan and US Central 9 am – 9 pm; Manitoba and Eastern 10 am – 10 pm; Atlantic 11 am – 11 pm. From March 14, add one hour if your clocks go forward. Closed Saturday and Sunday."
- **Correction to the 12-30 entry:** it gave one figure each for Mountain and Central. Alberta and Manitoba also stopped changing clocks in 2026, so they differ from US Mountain and US Central in winter. Checked against the IANA time-zone database (tzdata 2026.6).
- Fixed the Arizona sentence on the Cox page: Arizona matches Vancouver all year.
- City pages were not touched (separate routine). Toronto, Ottawa, Montreal, Manhattan, Bergen County and Miami still show 11 am – 11 pm Eastern and need 10 am – 10 pm. Calgary's 9 am – 9 pm is correct all year.
- `sitemap.xml` lastmod was left alone: this is a small wording change, not new content.

### Next steps
1. **March 14, 2027:** switch to summer hours (US Pacific 8–8, US Mountain 9–9, US Central 10–10, Eastern 11–11, Atlantic 12 pm – 12 am; Alberta, Saskatchewan and Manitoba unchanged). Switch back on November 7, 2027.
2. The routine's stored instructions still list the old equivalents; the owner should update them.

## 2027-01-01
- Priority items 1–6 are on `main` and no home-support PRs are open. Took the iCloud idea from the 12-31 list. The iPhone page has one short FAQ on it; no page covered the full answer.
- Added `/blog/icloud-storage-full` ("iCloud Storage Full: Real Message or Scam? What to Do", BlogPosting + Breadcrumb JSON-LD). Covers checking in Settings, signs of a fake, what to do after clicking or paying, what stops when iCloud is full, the risk of deleting synced photos, and five ways to make room.
- Sources: search summaries of Apple's "Manage your iCloud storage" (108922), iCloud backups guide and scam guidance (102568), and April 2026 Malwarebytes coverage of the scam. support.apple.com is blocked in this session, so no Apple page was opened and no step was checked on a live iPhone. The small-versions warning, email clean-up steps and 30-day Recently Deleted figure are general knowledge (the last is already on the iPhone page).
- Brand notice (Apple) at top and bottom, never-call-first statement, $100 CAD, no charge if not fixed, US price and phone notes, standard winter hours.
- Linked from the iPhone page, the new-iPhone post, the Gmail storage post, the email-help page and the blog index (list and JSON-LD). Added to `sitemap.xml`; bumped lastmod for those five pages.
- The Gmail and Bluetooth posts had missed the 12-31 winter-hours pass; both now have the standard wording.
- Target keywords (CA + US): iCloud storage full scam, is the iCloud storage full message real, iCloud storage full what to do, iCloud full email scam, free up iCloud storage without losing photos.
- `scripts/seo_audit.py`: 0 errors. No new owner TODOs.

### Next steps
1. Blog ideas: "Yahoo Mail not working", "Why won't my computer turn on?" (safe checks first; many causes need a local shop).
2. Link the new computer setup page from the Mac, ASUS, Acer and Surface pages.
3. Leave the iPhone and printer-offline post titles alone until late January 2027.
4. March 14, 2027: switch the hours wording to summer (figures in the 12-31 owner-decision entry).

## 2027-01-02
- Priority items 1–6 are on `main` and no home-support PRs are open. Took the Yahoo Mail idea from the 01-01 list. Yahoo is a core email service and only had passing mentions on the email-help page.
- Added `/blog/yahoo-mail-not-working` ("Yahoo Mail Not Working or Not Getting Email? What to Check", BlogPosting + Breadcrumb JSON-LD). Starts with one test (does mail.yahoo.com work?) and sends the reader to sign-in, missing email or mail-app steps. Also covers fake Yahoo support numbers, unknown filters or forwarding as a sign of a break-in, app passwords, and the 12-month inactive mailbox rule.
- Sources: search summaries of Yahoo Help (SLN3517, SLN15241, SLN6349, SLN2090, SLN29338). help.yahoo.com is blocked in this session, so no Yahoo page was opened and no step was checked on a live account. The 20 GB figure comes from third-party reports, which conflict on regional cuts; recheck it when this page is next edited. The lockout, older-Outlook, Rogers/AT&T reset and local-only email advice is general knowledge.
- Brand notice (Yahoo, Microsoft, Apple, Rogers, AT&T) at top and bottom, never-call-first statement, $100 CAD, no charge if not fixed, US price and phone notes, standard winter hours.
- Linked from the email-help page, the Gmail storage post and the blog index (list and JSON-LD). Added to `sitemap.xml`; bumped lastmod for those three pages.
- Target keywords (CA + US): Yahoo Mail not working, Yahoo Mail not receiving emails, can't sign in to Yahoo Mail, Yahoo Mail storage full, Yahoo Mail not working in Outlook. AT&T wording is for US searches, Rogers for Canadian ones.
- `scripts/seo_audit.py`: 0 errors. No new owner TODOs.

### Next steps
1. Link the new computer setup page from the Mac, ASUS, Acer and Surface pages.
2. Blog idea: "Why won't my computer turn on?" (safe checks first; many causes need a local shop).
3. Leave the iPhone and printer-offline post titles alone until late January 2027.
4. March 14, 2027: switch the hours wording to summer (figures in the 12-31 owner-decision entry).
