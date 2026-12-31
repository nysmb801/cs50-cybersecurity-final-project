# Slide Outline — Quantum CatDV Server (December 2026)

10 slides. On-slide text stays sparse — the voiceover carries the story.
edX username (smb801) and recording date (December 30, 2026) are filled in; slide 1 and the opening
narration must match exactly.

---

## Slide 1 — Title / compliance slide (CS50-required)

**Title:** When Anybody Can Make Themselves Admin
**Subtitle:** The Quantum CatDV Server zero-days, December 2026

On-slide text (all of it, exactly as CS50 requires):

- Joshua Jordan
- Brooklyn, New York
- edX username: smb801
- GitHub username: nysmb801
- Recording date: December 30, 2026
- Incident: December 2026
- CVE-2026-156441 and CVE-2026-156442

Visual: clean title slide, dark background, one line of small print at the bottom:
"CS50 Introduction to Cybersecurity — Final Project."

## Slide 2 — Why I picked this

- 23 years in media and ad tech
- Media systems hold the crown jewels
- This one let a stranger mint the keys

Visual: simple career strip — Viacom → NBCUniversal → AT&T/Xandr → Spectrum Reach.

## Slide 3 — What CatDV actually is

- Media asset management (MAM)
- The catalogue: find it, organize it, share it
- Broadcasters, studios, sports, newsrooms
- Server sits next to the storage

Visual: diagram — editors/producers → CatDV Server → media storage. Label the server
"the map + the keys."

## Slide 4 — What happened, in one breath

- Confirmed incident, real customer, version 10.8.0
- Attackers created admin accounts — no login needed
- Signed in, then wrote files to the server
- No confirmed data deletion; victim unnamed

Visual: three-step strip — Create admin → Sign in → Write files.

## Slide 5 — Flaw one: the open door

- CVE-2026-156441 — CVSS 9.1, Critical
- Missing authentication (CWE-306)
- Account creation didn't check who was asking
- No password stolen. No one phished.

Visual: a door with a "make your own key" sign; or the CVSS vector broken into plain
words: Network / Low complexity / No privileges / No interaction.

## Slide 6 — Flaw two: the inside job

- CVE-2026-156442 — CVSS 7.7, High
- SQL injection (CWE-89) in reporting
- Needs a highly privileged account…
- …which flaw one just handed you
- Result: arbitrary file write on the server

Visual: report query box with input bending the query; arrow from "admin account"
(slide 5) into "reporting function."

## Slide 7 — The chain

- Reach the server
- Mint an admin
- Log in like you belong there
- Abuse reporting → files on the host
- Patching doesn't remove accounts already made

Visual: five-box chain diagram, left to right, last box highlighted: "the patch
doesn't evict."

## Slide 8 — Timeline: the fix came before the alarm

- Early Dec 2026 — 10.8.1 fix released ("mandatory")
- Dec 21 — CVE records published
- Dec 23 — CISA KEV: actively exploited
- Dec 26 — federal remediation deadline

Visual: horizontal timeline. Callout: "Patch existed ~2 weeks before the loud warning."

## Slide 9 — How this maps to the course

- Securing Accounts — admin creation with no auth
- Securing Software — SQL injection, unneutralized input
- Securing Systems — file write, host-level impact
- Securing Data — catalogue, config, credentials at risk

Visual: four quadrants, one course topic each, one line each. Keep it clean.

## Slide 10 — How we don't end up here

- Patch now — or take it offline
- Audit every admin account after patching
- Keep MAM off the public internet
- Auth on every critical function
- Parameterized queries; least privilege
- Alert on new admins and new files

Visual: checklist graphic. Closing line on slide: "The strongest password in the
world doesn't help if anybody can make themselves an account."
