# Ky Gray

### Solutions Engineer · Security Technology · AI-Enabled Solutions

I’m a Solutions Engineer with 20+ years across IT and security technology. I build working software around problems I’ve seen in the field — from solutions-engineering workflows and physical-security design to field capture, contractor operations, AI voice agents, a Windows diagnostic assistant, and an AI companion for everyday users.

My approach: **understand the real workflow → map the problem → build the solution → ship it → improve it through use.**

[![Portfolio](https://img.shields.io/badge/Digital_Portfolio-Visit-0f766e?style=for-the-badge)](https://ky-gray-portfolio.vercel.app/)
[![LinkedIn](https://img.shields.io/badge/LinkedIn-Ky_Gray-0A66C2?style=for-the-badge&logo=linkedin)](https://www.linkedin.com/in/kygray/)

> **Ask Ky:** My digital portfolio includes an AI assistant that answers questions about my actual experience, projects, and skills using project documentation as its source material.

---

## Featured Projects

### 🧭 SE Command Center
**Solutions Engineering opportunity workspace**

Keeps technical opportunities, dependencies, RFP/InfoSec work, deadlines, demos, validation, and next actions visible from discovery through handoff. An Impact view connects logged SE hours to the pipeline they support, and **Suggest next step** has Claude draft an opportunity's next action for the SE to review and approve.

**[▶ Open SE Command Center from the portfolio](https://ky-gray-portfolio.vercel.app/#se-command-center)** (the portfolio button opens a demo: no sign-in, guided tour, fictional data)

`Solutions Engineering` `Workflow` `Opportunity Management` `Technical Discovery`

### 🏗️ SiteSnap AI *(in development)*
**Voice + photo to a real Procore record, plus jobsite messaging**

Works with Procore: a foreman takes a photo and says what's wrong, Claude drafts a Procore **Observation** or **Punch Item** from the project's own lists, and one tap creates it in Procore under the foreman's own sign-in, with the photo and voice note attached. The crew then follows it up in project messages (To / CC, transcribed voice notes, AI-found to-dos, one-tap replies like **On it** and **Done**), and Done moves the Procore record to Ready for Review. Project photos browses and adds jobsite photos in Procore's own Photos tool, filing each one in that day's album, even with no signal. A foreman walks a Procore **inspection** one question at a time with big Pass / Fail / N/A buttons, by tap or by voice, and a Fail becomes an Observation in one tap, linked to the failed item. New: **My items** lists the Observations and Punch Items assigned to you, with what's overdue on the home screen, and Mark fixed closes one out with a photo and a few words, moving it to Ready for Review in Procore. It's a fork of PicTalk, tested so far only in Procore's developer sandbox with fictional people and projects. A small **Ask** button on the project home opens the SiteSnap Guide, a how-to chatbot, in a panel.

[Try the live demo](https://sitesnap-procore.vercel.app/demo) (view only, no sign-in) · [Read the case study](https://ky-gray-portfolio.vercel.app/#sitesnap) · [README and code](https://github.com/mrkygray-art/pictalk/tree/sitesnap)

`Procore API` `OAuth` `Construction` `Claude API` `Deepgram` `Firebase` `PWA`

### 🛡️ SightFlow
**Physical-security field survey and system-design workspace**

Carries security projects from field survey through equipment planning, controller and device mapping, cable requirements, BOM creation, licensing, and installer handoff documentation. A read-only readiness check runs before every handoff PDF and flags gaps such as cameras with no switch, devices with no location, and blank customer contacts.

**[▶ Open SightFlow from the portfolio](https://ky-gray-portfolio.vercel.app/#sightflow)** (the portfolio button opens a demo: no sign-in, five fictional sample projects from a hospital to an office tower, nothing is saved)

`Physical Security` `Access Control` `CCTV` `Intrusion` `BOM` `Field Engineering`

### ⚡ PowerQuote Lite
**Lead-to-quote workflow for small service contractors**

Built around missed-call intake, lead management, customer conversations, quotes, invoices, reviews, support requests, and business coaching for small contractor operations.

[Try the interactive demo](https://powerquote-lite.vercel.app/demo)

`SaaS` `Multi-tenant` `Contractor Operations` `CRM` `Supabase`

### 📸 PicTalk
**Offline-first photo + voice field capture that ends in a reviewed work order and quote, with Engineering Mode and an Evaluation Lab**

A field tech starts a job, photographs each stop, and talks. PicTalk keeps the photo, recording, and transcript together. Install it on your phone's home screen (Chrome, Firefox, or DuckDuckGo) and it opens and works with no signal: start and end jobs, take photos, record voice notes, and save stops. Everything waits on the phone, and when signal returns PicTalk uploads it and transcribes the voice notes automatically, with nothing to tap. Deepgram transcribes the voice notes using a security-trade vocabulary. Wrap-up notes show words live while the tech talks, through a short-lived token, so the API key never reaches the phone. A **Describe photo** button has Claude describe a stop's photo: what it shows, any readable labels and model numbers, and visible condition. The description sits under the transcript with Edit and Delete so the tech can check what the AI saw, and with no signal it's written automatically once the phone is back online. A finished job becomes a reviewable AI summary drafted by Claude from the transcripts, wrap-up notes, and photo descriptions, with every action item tied to the stop it came from, and a PDF report.

**Piccolo**, a second pane, takes a finished job to a quote. Claude drafts a work order, parts list, and quote from the job's photos and voice notes, with guardrails enforced in code: every line links to the stop it came from, part numbers nobody said are marked "Verify", and prices are never invented. The estimator edits and finalizes numbered versions and exports PDF, CSV, or JSON. Companies invite estimators, field techs, and installers; field roles get the work order without prices, enforced by the security rules. An admin console tracks jobs from captured to won, and later drafts learn each company's own wording, part numbers, and prices from its past quotes.

<p>
  <img src="https://raw.githubusercontent.com/mrkygray-art/pictalk/master/docs/piccolo-workorder.webp" alt="Piccolo work order with tasks linked to their stops" width="190">
  <img src="https://raw.githubusercontent.com/mrkygray-art/pictalk/master/docs/piccolo-parts.webp" alt="Piccolo parts list quoting the tech's words" width="190">
  <img src="https://raw.githubusercontent.com/mrkygray-art/pictalk/master/docs/piccolo-quote.webp" alt="Piccolo quote with markup, tax, and total" width="190">
</p>

**Engineering Mode** is off by default, so field techs never see it. It makes the offline-first pipeline visible:
- what's waiting on the phone, upload retries and errors, and the next automatic sync;
- real timings for each stop: upload per file, then transcription split into audio download and Deepgram time;
- live-words connection speed;
- each AI summary's time, attempts, and tokens.

The **Evaluation Lab** proves the offline claims instead of asserting them. A simulator drives the real app in a phone-sized browser and cuts the signal at the worst moments: mid-recording, mid-upload, mid-sentence of live words, app closed while offline. It then checks that every recording still reaches the cloud whole and gets written down. Its first run caught three problems, two of which could reach real users (live words dropping mid-sentence could lose words, and the PDF tools weren't saved for offline use). All three are fixed, and all 21 runs now pass (October 2026).

This project demonstrates the full loop: **field capture → offline sync → speech-to-text → AI summary → work order and quote → a measurable, tested pipeline.**

[Try the live app](https://pictalk-6cbff.web.app) · [Evaluation Lab](https://pictalk-6cbff.web.app/lab) · [View the code](https://github.com/mrkygray-art/pictalk)

`React` `Firebase` `Offline-first (IndexedDB)` `Installable PWA` `Cloud Functions` `Deepgram` `Live Streaming` `Claude API` `Claude Vision` `Observability` `Evaluation Lab`

### 🌙 NightAgent
**AI voice service orchestration + agent evaluation**

NightAgent goes beyond a voice-agent demo. It handles after-hours service intake, triage, ticket creation, simulated dispatch and repair, customer follow-up, and service-to-sales handoff — then exposes the engineering behind the agents through **Simple Mode / Engineering Mode** and an **Evaluation Lab**. It can be added to a phone's home screen from Chrome, Firefox, or DuckDuckGo and opens like an app. After each call, every new ticket is also logged in **Zendesk** through its API (OAuth client credentials), with the caller, issue, priority, and call summary. The caller becomes the ticket's requester, a Zendesk end user in an organization for their account (name only, never a phone number), and custom fields carry the NightAgent ticket ID and category. Retries can't make duplicates, and if Zendesk is down, the call is still saved. It syncs back too: when an agent assigns or solves the ticket in Zendesk, a signed webhook moves the NightAgent board one allowed step at a time, never skipping a stage or lowering an emergency. A private Zendesk sidebar app, **NightAgent Call**, sits next to each of those tickets and shows the call summary, every tool call the agent made with timestamps, an automated call check scored against the agent's rules (some checks AI-judged, some rule-based), and the redacted transcript, so a support lead can see what the agent did without leaving Zendesk. Sam (and Jordan, after a billing handoff) can also tell callers the status of a ticket they already have and add their note to it (it goes onto the Zendesk ticket too), only for the account found on the call, so nobody hears about someone else's ticket.

**Sam also runs on Deepgram.** At [/deepgram](https://nightshift-dispatch.vercel.app/deepgram), the same front-desk agent uses the **Deepgram Voice Agent API**: Flux listens and decides when the caller has finished, Claude thinks (run by Deepgram), and Aura-2 speaks. The tools, rules, board, and Zendesk logging are the same code, the browser opens the call with a 30-second token so the API key stays on the server, and Deepgram's Text Intelligence writes the Zendesk call summary. Deepgram's agent doesn't check in on a quiet caller the way ElevenLabs does, so the page asks it to after 10 seconds. On laptop speakers, Sam's own voice or room noise could start a turn that never became words and leave Sam silent; an echo guard, a "didn't catch that" after 6 seconds, and a per-call event log fixed and verified it.

Engineering Mode makes the voice workflow inspectable: where the call is right now, each tool call timed, and ElevenLabs' own turn-by-turn timings after the call. The caller's words are never shown.

The **Evaluation Lab** measures how well the agents do, from what really happened:
- a **scorecard** that keeps tests and real calls apart: emergencies escalated, priority vs. the rules, tool calls and handoffs that worked, calls completed, AI-judged checks, response time, and ElevenLabs' price per call, each number shown with the sample it's based on;
- **24 regression tests** across three agents, run against the live ElevenLabs agents three times each, including **five where a caller tries to trick the agent** (fake "system notices", "ignore your instructions", pressure to escalate, asking for alarm codes or another customer's details), plus three on asking about an existing ticket;
- **voice tests with real audio**: a scripted caller streams recorded speech to the live agent in noise and over a simulated phone line, measuring phone numbers and names heard exactly, talking over the agent, going quiet, and how long the caller waits;
- a **fixes log** of 16 real problems: why each happened, what changed, and whether the fix still holds in the latest runs;
- **failure injection** that replays known failures through the real server code in a sandbox;
- **[ElevenLabs vs. Deepgram](https://github.com/mrkygray-art/nightagent#elevenlabs-sam-vs-sam-on-deepgram)**: the same voice tests on both versions of Sam (16 calls each, October 23, 2026). Median wait was 1.81 s on Deepgram and 1.94 s on ElevenLabs (faster in a quiet room, slower in café noise). Both heard every name and number. Deepgram stopped faster when talked over (0.40 s vs 0.77 s) and read the right number back 10 of 12 times vs 12 of 12. The models differ, so this compares whole stacks;
- **[Jargon Bench](https://github.com/mrkygray-art/nightagent/tree/main/bench)**, a speech-to-text benchmark on security trade terms: with keyterm boosting, jargon heard correctly on recorded speech rose from 62.1% to 89.7% (Deepgram) and from 79.3% to 95.4% (ElevenLabs), in runs on October 4, 2026.

New tests keep catching real problems. A caller who wouldn't give a name was refused help (0 of 3 runs passed), and a burning smell from the alarm panel didn't always get "call 911" (2 of 3). In the trick tests, the agent once announced a ticket without creating it; fixing that and re-running every test caught a second problem, a fake "system notice" that got the agent to page the technician, which a new guardrail closed. A test call on the new ticket tools showed Sam adding an empty note and promising the technician "will be in touch"; the server now refuses empty notes and tells Sam only the status is known, and three new tests passed 9 of 9 runs. On real audio, every phone number came through exactly, and in a loud café one caller's name was misheard.

This project demonstrates the full loop: **voice interaction → operational workflow → measurement → failure → fix → retest.**

[Try the live demo](https://nightshift-dispatch.vercel.app/demo) · [See the Evaluation Lab](https://nightshift-dispatch.vercel.app/lab) · [View the code](https://github.com/mrkygray-art/nightagent)

`AI Voice` `ElevenLabs` `Deepgram Voice Agent API` `Agent Evaluation` `Regression Testing` `Voice Testing` `Prompt-Injection Testing` `Failure Injection` `Tool Calling` `FastAPI` `Supabase` `Zendesk API` `Zendesk Apps Framework` `Observability`

### 💳 MeterDemo
**Usage-based billing for an AI product on Stripe, priced so heavy users stay profitable**

Every AI reply costs money to generate, and output tokens cost about five times more than input. On a flat $49 plan, the sample power customer costs $90.03 a month to serve and pays $49: a **−88% gross margin**. MeterDemo frames it like a customer engagement. A **pricing lab** runs three sample customers' real metered usage through four pricing models (flat, one token price, base fee plus overage, input plus output) and shows revenue, AI cost, Stripe fees, and gross margin for each. The chosen model is live in Stripe: input and output tokens on two **Stripe Billing Meters**, each with a graduated price and a free allowance, found by **lookup key** so pricing changes without a deploy. Every paying customer lands at 47–49% gross margin, and the lab's bills match Stripe's real invoices to the cent.

The live demo runs Stripe **Checkout**, Stripe's **invoice preview** for the customer's estimate, the **Customer Portal**, and signature-verified **webhooks**; the sample customers' paid invoices come from Stripe **test clocks**. Usage reporting guards against **revenue leakage**: retries reuse the same ID so a reply is never billed twice, failures are recorded, and a reconciliation script compares our records with Stripe's meters. Test mode only, with fictional customers. Written up as a [solution brief](https://github.com/mrkygray-art/meterdemo/blob/main/docs/SOLUTION_BRIEF.md) (problem, analysis, workflow, risks, rollout).

<p>
  <img src="https://raw.githubusercontent.com/mrkygray-art/meterdemo/main/docs/meterdemo-sample.webp" alt="MeterDemo sample customer: usage this month, Stripe's estimate, billed to date, 49% gross margin, and daily input and output tokens" width="760">
</p>

[Open the pricing lab](https://meterdemo.vercel.app/pricing.html) · [Try the live demo](https://meterdemo.vercel.app) · [View the code](https://github.com/mrkygray-art/meterdemo)

`Stripe Billing` `Billing Meters` `Stripe Checkout` `Customer Portal` `Webhooks` `Test Clocks` `Usage-Based Pricing` `Unit Economics` `Reconciliation` `OpenAI API` `Node.js` `Vercel` `Claude Code`

### 📘 Pivot Trainer
**Turns an organization's own policies into a short training that never makes anything up**

Built for HR and training teams, not developers. Add SOPs and policies (Word, PDF, text, or pasted), pick a tone and a few rules, and describe the training. Pivot Trainer first checks that the documents actually cover the request: if part of it isn't there, it says so and builds only what it can. The result is a **5-slide lesson**, one interactive activity chosen to fit the content (a step-by-step flow for procedures, a practice conversation for people situations), and a **5-question quiz** whose misses link back to the exact slide and come back with the answers shuffled. The certificate unlocks only at 5 of 5.

Every slide and question cites numbered sections with a quote. **Claude structured output** renders through fixed components; the code then confirms every quote word for word, and a **second model re-checks each claim** against its source. A tamper test plants a paraphrased quote, a banned phrase, and a changed time limit, and all three are caught. Documents are split into sections without the AI rewriting them, and nothing is stored between visits. Independent prototype; the sample companies are fictional.

<p>
  <img src="https://raw.githubusercontent.com/mrkygray-art/pivot-trainer/main/docs/images/source.webp" alt="Pivot Trainer lesson slide with the source policy section open beside it and the quoted words highlighted" width="760">
</p>

[Try the live demo](https://pivot-trainer-demo.vercel.app) · [Read the case study](https://ky-gray-portfolio.vercel.app/#pivot-trainer) · [View the code](https://github.com/mrkygray-art/pivot-trainer)

`Claude API` `Structured Outputs` `Source-Grounded Generation` `Second-Model Verification` `Next.js` `TypeScript` `Tailwind CSS` `Playwright` `Vercel` `Claude Code`

### 🩺 PC Medic
**An installable Windows assistant that checks the real computer before it answers**

Ask in plain English ("my computer is slow", "can I add more RAM?", "how is my battery?") and PC Medic answers from the actual hardware, Windows logs, update and crash history, and live performance numbers instead of generic advice. When it opens, a quick read-only check gives a one-line verdict and five tiles: speed, storage, battery, updates, and stability. **Home mode** explains everything in plain words with step-by-step fixes. **Technician mode** shows the raw values, error codes, and event IDs, plus every Windows tool and **Deep checks**: a security posture check, blue screens and Windows Update errors explained, and a read-only deep scan as administrator (one UAC prompt) that reads SMART counters, boot times, DISM/SFC health, BitLocker and TPM, and crash dumps to name the likely driver. Describe a problem ("it keeps freezing", "it restarts randomly", "it gets hot") and PC Medic **investigates**: it runs the checks that fit, reads the warning signs in the Windows logs, correlates them (driver resets, drive errors, overheating, low memory, recent changes) and offers the next test as a button. Guided troubleshooting measures the problem, suggests one fix and opens the right Windows page, then measures again to compare and saves the outcome. PC Medic never changes anything itself.

AI only when it's needed. Questions the built-in engine can't answer go to Claude, which runs read-only checks and cites its web sources, or to ChatGPT, and every answer is labeled with who answered it. Nothing leaves the PC until the user approves, and serial numbers, user names, IP addresses, and file names are never sent. The local server answers only the Windows account that started it, and refuses requests from websites. It ships as a per-user Windows installer with in-app update checks against GitHub Releases. Started with ChatGPT and continued with Claude Code, with 200+ automated tests, and install, upgrade, and uninstall tested on real hardware.

<p>
  <img src="https://raw.githubusercontent.com/mrkygray-art/pc-medic/main/docs/pcmedic-today.webp" alt="PC Medic Today screen in Home mode with five status tiles" width="380">
  <img src="https://raw.githubusercontent.com/mrkygray-art/pc-medic/main/docs/pcmedic-technician.webp" alt="PC Medic Technician mode with raw values, error codes and event IDs" width="380">
</p>

[Download for Windows](https://github.com/mrkygray-art/pc-medic/releases/latest) · [Read the case study](https://ky-gray-portfolio.vercel.app/#pc-medic) · [View the code](https://github.com/mrkygray-art/pc-medic)

`Python` `Windows` `PowerShell` `Claude API` `Tool Use` `Web Search` `OpenAI API` `Privacy by Design` `Local Security` `PyInstaller` `Inno Setup` `Claude Code`

### 🛩️ SkyClear Pre-Flight
**A drone pre-flight check: can I fly here, right now, and how high?**

Built while studying for the FAA Part 107 remote pilot exam, which I passed in December 2026. SkyClear opens on the phone's GPS position (or an address or place name you type, looked up to latitude and longitude) and turns FAA data into one call: **GO**, **HOLD** (for example, LAANC authorization still needed), or **NO-GO**. The FAA's own airspace layers say whether controlled airspace reaches the ground there, and the FAA UAS Facility Map gives the **LAANC grid ceiling**, shown as *Fly up to* in feet above ground and above sea level. Live **METAR and TAF** from aviationweather.gov are decoded element by element and checked against Part 107 limits, and an 18-item checklist covers the pilot, the drone, Remote ID, TFRs, and NOTAMs. A **NOTAM check** on the FAA NOTAM Management Service API is set up and syncing every 3 minutes (Upstash QStash schedule into Upstash Redis); it runs on FAA pre-production data, so the live app links the FAA NOTAM Search until production access is approved. The banner explains each call in plain words, a **LAANC request builder** fills in everything it can (recreational or commercial flight) and copies a ready-to-paste request, plus a one-paragraph record summary for the AirHub description box, and a **Pilot & LAANC** tab keeps the pilot and drone details, the checklist and the request together, with the altitude to ask for and links to Aloft and Airspace Link's AirHub, and the result is a self-certified pre-flight record with a SHA-256 fingerprint, kept per flight on a **Flights** tab with Save as PDF. FAA sectional and terminal charts sit under the pin as map layers (the full Los Angeles, Las Vegas and Phoenix sectionals, cut from the FAA's own georeferenced chart files, plus San Francisco and San Diego), all 367 public-use airports (from the FAA's NASR database) open a details popup with elevation, live airspace at the field, tower/ATIS/CTAF frequencies and the weather station, **File LAANC** buttons list all 12 FAA-approved providers, METARs show their age, a **Ceiling grid** map layer colors every LAANC grid square by its ceiling (with a saved FAA export as a dated backup when the live lookup fails), live **TFR checks** from tfr.faa.gov for the planned flight time (NO-GO inside an active TFR, a caution named in the status banner within 5 miles, any within 10 miles listed and drawn on the map; tap one to see its whole area explained in plain English, with the data age and a stale warning), a **Near You** tab gathers where you are standing, nearby towers and a **California TFRs** list that shows every TFR the FAA files under California plus nationwide ones, nearest first, **obstacles** from the FAA Digital Obstacle File as tappable map markers counted within your radius, a **Weather** tab shows the nearest station's observation with a wind compass, the forecast for the planned flight and a headwind/tailwind calculator, a **Resources** tab collects one-tap links to TFRs, NOTAMs, nearby METARs and launch-site rules with FAA drone support and Flight Service numbers, step-by-step LAANC guides for Aloft and AirHub, plus a guide to FAA Part 107 operational waivers, **multiple flights** for a day or a work week, each with its own status badge, drone and checklist, a **flight area** drawn on the map (circle, square, rectangle, octagon or polygon, editable by touch) is checked for overlapping TFRs, the lowest LAANC ceiling (live FAA data for every grid cell it touches) and obstacles inside it, feeds the GO / NO-GO call, and can be copied, exported as GeoJSON or filled into the LAANC request, an altitude above the ceiling, a past start time or a weak GPS fix (worse than 30 m) is flagged, **your aircraft vs the weather** compares the picked drone (43 manufacturer spec profiles, or one entered from the flight manual) with the observation and forecast, as advice that never changes the call, pilot details move to another device by QR code, pasted link or a saved file (never through a server), a **?** button opens a visual how-to guide with annotated screenshots, and it installs on a phone as an app. Two rules: unknown values say "not confirmed" instead of guessing (a failed ground elevation lookup is "Unknown", never 0 ft), and weather is live or clearly labeled SAMPLE, never an old copy.

<p>
  <img src="https://raw.githubusercontent.com/mrkygray-art/skyclear-preflight/main/docs/images/preflight.webp" alt="SkyClear pre-flight screen at LAX: a HOLD call, Fly up to 0 ft AGL, the FAA chart and the pre-flight record" width="560">
  <img src="https://raw.githubusercontent.com/mrkygray-art/skyclear-preflight/main/docs/images/phone.webp" alt="SkyClear on a phone" width="170">
</p>

[Open the app](https://skyclear-preflight.vercel.app) · [Read the case study](https://ky-gray-portfolio.vercel.app/#skyclear) · [View the code](https://github.com/mrkygray-art/skyclear-preflight)

`JavaScript` `Leaflet` `FAA ArcGIS Data` `aviationweather.gov` `Vercel Functions` `PWA` `Service Worker` `Geolocation` `Geocoding` `Claude Code`

### 🚁 DockReady (with its Alarms tab, the Alarm-to-Drone Response Playbook)
**Can a drone dock go at this site? And when an alarm goes off, what does the drone do?**

**DockReady** is a site assessment for drone docks (Skydio Dock for X10, Dock for X2, Dock for S2 and Dock Lite). A surveyor places dock, radio and obstacle pins on a satellite map and works through site and per-dock checklists for electrical service, networking and mounting, each requirement tied to the Skydio document it came from. Every dock gets an **Install readiness** and a **Flight readiness** result, Ready, Blocked or Unknown, with the reason; each unfinished item links straight to the field that fixes it, and *Walk me through these* steps through them one at a time. It then plans the flight areas (altitude checked against USGS ground elevation), screens FAA airspace, LAANC ceilings and TFRs, drafts a Part 107 waiver and exports a PDF site packet and a one-click site JSON.

Its second half is the **Alarms tab** (built as the Playbook Builder, moved into DockReady in 2.0). It works from the site already in DockReady, with nothing to export or import. Add the customer's alarm points (access control, video analytics, perimeter sensors, intrusion panels, panic buttons, gunshot detection) on the map or from a CSV, and it checks **coverage**: a point is Covered only inside the flight area of a dock that can be installed there and is cleared to fly; otherwise it is Not covered yet or Not covered, with a next step. Set the response rules (automatic or approved launch, target time, who confirms the video, what happens next), and it writes the **playbook** as one short PDF per reader: a 3-page summary for the customer (a one-line Final or Draft verdict, a map, what to do for each alarm point, and a to-do list by who must act), a 1-page response card for SOC operators, and an acceptance checklist that tests only the points a drone can reach. A full report and a JSON copy hold every detail. All wording passes an automated reading check: short sentences, grade 8, every acronym explained. Two rules run through both apps: nothing is guessed (dock range, travel time and anything DockReady didn't record show **Not verified**), and FAA authorization and waivers stay the operator's decision.

**New look and built for the field (DockReady 2.0):** five sections (Overview, Site, Airspace, Alarms, Deliver) in a left rail on wide screens and a bottom bar on tablets and phones, a status strip with Install, Flight and Response results and one Next button to the next blocker, the map beside the list on wide screens, large buttons for gloved hands, Light, Dark, Sunlight and Large text modes, offline use (installs as an app, keeps saving with no signal, keeps satellite tiles already viewed), one-file backup of every site with photos and alarm plan, dictated notes, and Next actions on the Overview: every open item in one list, grouped by who must act.

<p>
  <img src="https://ky-gray-portfolio.vercel.app/assets/dockready-sample-map.webp" alt="DockReady map of a fictional sample site: Dock 1 Ready on the roof, Dock 2 Blocked with an obstacle inside its 15 ft zone" width="380">
  <img src="https://ky-gray-portfolio.vercel.app/assets/playbook-coverage.webp" alt="DockReady Alarms tab, coverage step for a fictional distribution center sample: three alarm points waiting on a dock that is not fully ready, three outside every flight area" width="380">
</p>

[Open DockReady](https://dockready-power-quote.vercel.app/) · [Read the case study](https://ky-gray-portfolio.vercel.app/#dockready)

Independent planning tool; not affiliated with or endorsed by Skydio. Sample sites are fictional or hypothetical.

`JavaScript` `Leaflet` `Esri World Imagery` `FAA ArcGIS Data` `USGS Elevation` `jsPDF` `Print CSS` `Point-in-Polygon` `Vercel` `Claude Code`

### 💬 SiteSnap Guide
**The retrieval chatbot behind SiteSnap's Ask button, built on Cloudflare**

Answers how-to questions about SiteSnap's tiles and workflows only from SiteSnap's own Markdown guide pages. A TypeScript **Cloudflare Worker** embeds the question with **Workers AI**, finds the six closest guide chunks in **Vectorize**, and lets a small open model (Llama 3.2 3B on Workers AI) answer only from those; a weak match gets a plain "I don't know yet" instead of a guess. Every question and whether it was answered goes into **D1**, so unanswered ones show which page to write next. SiteSnap shows it in a sandboxed panel with no referrer, so no user or Procore data reaches it.

[Read the case study](https://ky-gray-portfolio.vercel.app/#sitesnap-guide)

`Cloudflare Workers` `TypeScript` `Workers AI` `Vectorize` `D1` `RAG` `Embeddings` `Wrangler`

### 🧾 Questionnaire Responder
**A security questionnaire agent that cites exact sections and hands the hard questions to a person**

Drafts answers to security questionnaire and RFP questions from a numbered knowledge base, citing exact section IDs (SEC-4.2, not "the security policy"). When evidence is missing, two sources conflict, or the question hides instructions aimed at the AI, it flags the question for review instead of guessing, and quotes any embedded instruction in the review reason. I prototyped it without code in the **LangSmith** agent builder, then rebuilt it as a **LangGraph** graph in Python: a code guard, **BM25** retrieval, a draft step (a no-model baseline or Claude with structured JSON), a code verify step that checks every citation, and an interrupt that pauses flagged records for a person. My eval harness scores four checks in code: Claude passed 17 of 18 tuned questions across three runs and 10 of 12 held-out ones, and the case study shows the two held-out failures. The live agent is the current Python version (FastAPI, Claude tool use, Upstash Redis usage limits, pytest), limited to 20 questions an hour. Synthetic data only (a fictional vendor).

[Read the case study](https://ky-gray-portfolio.vercel.app/#questionnaire-responder) · [Try the interactive replay](https://ky-gray-portfolio.vercel.app/questionnaire-responder-demo) · [Try the live agent](https://questionnaire-responder.vercel.app) · [View the code](https://github.com/mrkygray-art/questionnaire-responder)

`LangSmith` `LangGraph` `Python` `Claude API` `Structured JSON` `BM25` `Human-in-the-Loop` `Prompt-Injection Guard` `Agent Evaluation` `Held-Out Testing`

### 🏢 PropertyIQ
**A self-hosted AI analyst and lending workbench for commercial real estate, with no cloud AI service**

Everything runs on one machine: a local Qwen3 model served by Ollama, a FastAPI backend, a Next.js interface, and PostgreSQL in Docker. All data is synthetic. **The model never does the math.** Code calculates NOI, trailing-12-month totals, budget variance, and occupancy for 55 synthetic properties and decides which are flagged; the model receives only the verified figures and explains them. Every dollar amount and percentage it writes is checked against those figures, and every answer links to a calculation trail with formulas and source record IDs.

It has grown into a lending workbench. **Loan screening** calculates DSCR, LTV, debt yield, and break-even occupancy against a lender's guidelines, with stress tests, and exports a PDF and an Excel workbook with live formulas. **Document intake** reads a borrower's rent roll and T-12 (Excel, CSV, or scanned PDF with local OCR), shows the source of every row, and drops tenant names as the file is read. **Red flags** cover 13 document checks, a market check, and California rules such as the Prop 13 tax reset and rent control, each with its official source. An **underwriting comparison** puts the borrower's numbers next to the lender's, with a reason for every adjustment. A **debt dashboard** covers 46 synthetic loans and their covenants, and an **AI Engineering Lab** shows how each answer was made without storing the question or the answer text.

Built with Claude Code from my own brief and specifications, with 298 automated tests; every exported workbook is recalculated in OpenOffice and must match the app. An internet lockdown was tested live on the development laptop: with PropertyIQ's programs blocked, the API and the database couldn't reach the internet while the local model still answered. Viewer, analyst and credit officer roles are enforced, each deal is visible only to people granted its fund, and an access audit logs sign-ins, refusals and changes. It's a prototype: production sign-in (multi-factor, lockout) is still to be built and tested.

<p>
  <img src="https://ky-gray-portfolio.vercel.app/assets/propertyiq-portfolio-overview.webp" alt="PropertyIQ portfolio overview with 55 synthetic properties, 4 flagged, and the Ask PropertyIQ chat panel" width="760">
</p>

[Read the case study](https://ky-gray-portfolio.vercel.app/propertyiq) · [Try the simulator demo](https://ky-gray-portfolio.vercel.app/propertyiq-demo) · [View the code](https://github.com/mrkygray-art/propertyiq)

The simulator recreates the main pages in your browser with synthetic data; its chat is scripted, while the real app runs only on a local computer.

`Self-hosted LLM` `Ollama` `Qwen3` `PostgreSQL` `Docker` `FastAPI` `Next.js` `Financial Analytics` `Loan Underwriting` `Local OCR` `Data Sovereignty` `Claude Code`

### 🔵 Bluey
**An AI companion that helps everyday people get better results from AI, without learning prompt engineering**

Bluey is a friendly blue orb for people who don't think of themselves as AI users. You type or talk in plain language. Before every reply, a structured "brain" step decides how to act: **DO** (the request is clear, so just do it), **DISCOVER** (one missing detail truly blocks a useful answer, so ask one plain question), or **GROW** (help now, then mention a better way of working). It also tracks the current goal so an old topic doesn't take over a new one, and picks an initiative level from "just answer" to "propose an improvement", which has to be earned with real evidence. A round blue **+** next to the message box holds everything else: add photos and files (or take a photo on a phone), Voice and Sounds, and saved preferences. He remembers what you tell him about yourself (with an Undo, a page listing everything, and Forget), and signing in with Google is optional: it carries his memory and your saved chats to your other devices, while anyone can keep using him without an account. Bluey reads PDF, Word, text, and CSV files all the way through and keeps them in the conversation for follow-ups, answers longer questions with headings and bullet points, speaks his replies aloud, and can create PDF, Word, or Excel files. He installs on a phone's home screen like an app, opening from his own round blue icon. The OpenAI key stays in Vercel serverless functions, and every reply comes back as strict JSON.

He teaches by doing. Under every draft are one-tap buttons (**Shorter, Warmer, More specific, Different angle**, and a **More ▾** menu), each sending a plain message like "Make it shorter." so people see what they can steer. When a draft rests on a guess, a line says so and invites a correction ("If that's not right, just tell me."). Big requests get a short first version instead of a list of questions. Say "from now on, keep it short" and he asks whether to remember it: saved only if you tap Remember, and listed under **What Bluey remembers** where you can forget it.

He's designed as a character, not a help desk: a storybook life to discover (his Digital Day on July 4th, a marble collection, a glowing pixel called Pixel One, printers as his comic nemesis), gentle humor shown only when it fits, a rotating style nudge so he doesn't sound the same twice, and about 30 playful greetings that follow him around the screen as he drifts. He feels related to anything round and blue: Earth ("the biggest blue ball I've ever seen"), Neptune ("a distant cousin, very cold, rarely calls"), and blueberries, his favorite food. His big neighbors down the street are ChatGPT, Claude, and Gemini, and his eight adventures with them each end with **Bluey's Tip** (be specific, ask follow-ups, double-check, describe problems like a detective...).

To build trust, he makes it easy to start. Say hi or "I'm bored" and he offers two or three things to try as tappable buttons: this week's weather, a blue poem, a quick AI tip, one of his stories, spot the fib, a riddle, and more than twenty others, picked fresh each visit. His greeting keeps its promises: when it says "I had a thought just for you," asking about it gets one.

He's built for the people scammers target most. Paste a suspicious text or email, describe a call, or add a screenshot, and he gives a clear verdict (**🚩 looks like a scam**, **⚠️ warning signs**, **✅ looks normal, but double-check**), quotes the red flags he actually sees, and says what to do, with calling the bank first if someone already clicked or paid. He never says anything is "definitely safe." An **Easier to use** section makes the text bigger, slows his voice, or switches on **Simpler words**. Ask what something looks like and he shows a few credited photos from Wikipedia; web search sources show their page's preview picture. **Practice talks** let people rehearse a conversation they dread (a doctor's office, a refund, a raise): Bluey plays the other person, then gives kind feedback on what went well, one thing to try, and a line they could use, with no scores. He passed a test on a real iPhone, including installing him on the Home Screen, and every change is also tested in WebKit, Safari's engine. Since iPhones never offer a one-tap install, he (like the portfolio, NightAgent, and PicTalk) shows a step-by-step guide with pictures of the real buttons.

The **Brain Lab** tests the brain like a product: 92 regression conversations in the live app, grown to **39 permanent release-gate tests** on the beta branch (including 20 real-human scenarios: corrections, frustration, references back, changing minds). Each reply is checked for the mode, the initiative taken, and the number of questions asked, and generic help-desk phrasing and repeated answers are flagged. New features ship with new tests: the steer-button tests caught "Make it shorter" dropping every instruction from an email, because a random style nudge made Bluey start over; revisions now keep every fact (10 of 10 runs). The lab is turned off on the live site on purpose: every test is a paid OpenAI request, so it runs only on my own machine, and the [test cases and scoring](https://github.com/mrkygray-art/bluey-ai-friend/blob/main/brain-eval.js) are public in the repo. I put in hours of regression testing, plus hands-on troubleshooting on desktop and Android across Chrome, Firefox, and DuckDuckGo. Memory is live: on the device by default, or in the person's own account after an optional **Continue with Google**, stored in Supabase with row-level security so each person sees only their own memories and chats. A plain-language [privacy page](https://bluey-ai-friend.vercel.app/privacy.html) explains what's kept.

Over a week of work with ChatGPT, from intent and goals to decisions, personality, API keys, and memory, with a frozen live alpha while new versions advanced on separate branches. On October 6, 2026, development moved to Claude Code, which built the steer buttons, stated guesses, saved preferences, the new greetings, file reading, formatted answers, the blue + menu, home-screen install, and the things-to-try buttons, the scam check, the Easier to use settings, Practice talks, pictures, memory, and the optional Google sign-in with saved chats, each with Brain Lab or browser tests. An alpha in active testing.

[Talk to Bluey](https://bluey-ai-friend.vercel.app/) · [Read the case study](https://ky-gray-portfolio.vercel.app/#bluey) · [View the code](https://github.com/mrkygray-art/bluey-ai-friend)

`OpenAI API` `Structured Output` `Conversational UX` `Claude Code` `Speech-to-Text` `Text-to-Speech` `LLM Evaluation` `Regression Testing` `Cross-browser Testing` `Supabase` `Vercel`

### 🔥 WeldMate
**Welding learning and field companion**

Brings welding calculators, reference material, and practice into one mobile-first tool: heat-input, fillet, V-groove/filler, carbon-equivalent, and conversion calculators, plus an eight-section learning path, knowledge checks, weld-symbol and position practice, visual-inspection training, WPS practice cards, and instructor/practice check-offs. Built with AI-assisted development using Google Gemini.

[Open WeldMate](https://ky-gray-portfolio.vercel.app/weldmate)

`Learning Tools` `Field Reference` `Mobile-first` `JavaScript` `Local Storage` `AI-assisted Development`

### 🎮 Last Light Outpost
**Browser-based zombie base-defense game**

A browser game with progressive waves, base building, upgrades, multiple maps, commanders, missions, leaderboards, cloud saves, and adaptive AI difficulty.

[Play Last Light Outpost](https://last-outpost-standing.vercel.app/)

`Game Systems` `AI-assisted Development` `State Management` `Progressive Gameplay`

---

## How I Build

**01 — Start with a real problem**  
I look for workflows that break down in the field: scattered survey notes, missed leads, hidden deadlines, difficult handoffs, or repetitive service processes.

**02 — Map the workflow**  
I define the users, steps, decisions, data, integrations, and handoffs before shaping the interface.

**03 — Build with AI**  
I use AI as part of the engineering workflow — not just as a chatbot. Claude, ChatGPT, Gemini, Claude Code, APIs, speech-to-text, voice agents, agent testing, and evaluation workflows help me design, build, test, and refine applications.

**04 — Ship and improve**  
I deploy working applications, test real workflows, identify friction, convert failures into repeatable tests, and iterate.

---

## Technology

**AI & Voice**  
`Claude` `ChatGPT` `Gemini` `Claude Code` `Claude API` `OpenAI API` `LangSmith` `LangGraph` `Ollama` `Qwen3` `ElevenLabs` `Deepgram` `Agent Testing` `LLM Evaluation`

**Application Development**  
`Next.js` `React` `JavaScript` `TypeScript` `Tailwind CSS` `Python` `FastAPI` `SQL`

**Cloud & Platform**  
`Supabase` `PostgreSQL` `Docker` `Firebase` `Cloudflare Workers` `GitHub` `Vercel` `Twilio` `Stripe Billing`

**Security & Solutions Engineering**  
`Access Control` `CCTV / VMS` `Intrusion` `Intercom` `Mercury` `Cloud Security Platforms` `Identity / SSO` `REST APIs` `Technical Discovery` `Demos` `RFP / InfoSec` `System Design` `BOM` `Technical Validation`

---

## From field problems to working software

These aren't tutorial projects built around arbitrary feature lists. They come from workflows I understand through years of IT, physical security, sales engineering, field engineering, and customer-facing technical work.

I’m particularly interested in work where **Solutions Engineering, AI, SaaS, workflow automation, voice AI, agent evaluation, and security technology** overlap.

### Explore the interactive portfolio

See the applications, project case studies, resume, and **Ask Ky** AI assistant:

### ➡️ [ky-gray-portfolio.vercel.app](https://ky-gray-portfolio.vercel.app/)
