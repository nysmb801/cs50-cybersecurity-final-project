# Timed Script — Quantum CatDV Server

> Written to be read out loud, in Joshua's voice. Spoken text: 1,128 words. At a natural pace (~130 words per minute)
> that is about 8:40 — safely inside the strict 7–10 minute limit, with room to breathe.
> Timestamps below assume that pace; they are guides, not a metronome. [pause] = breathe. **Bold** = lean on that word.
> edX username (smb801) and recording date (December 30, 2026) are filled in;
> slide 1 says the same thing. If the recording slips to another day, update both.

---

## Slide 1 — Title (0:00–0:55)

What's good, everybody. My name is Joshua Jordan, I'm recording this from Brooklyn,
New York, on December 30, 2026. My edX username is smb801, and my GitHub username is nysmb801. This is my final project for CS50's
Introduction to Cybersecurity, and we're talking about an incident from December
2026 — CVE-2026-156441, and its partner, CVE-2026-156442. [pause]

Why'd I pick this one? I've spent 23 years in media and ad tech — Viacom,
NBCUniversal, AT&T and Xandr, now Principal Product Manager at Spectrum Reach,
running a digital ad serving platform. I know what these systems hold. And this
story is about what happens when the system guarding the content just... hands
out the keys.

## Slide 2 — Why this one (0:55–1:35)

Let me be clear up front. When people hear "media breach," they think stolen
movies, leaked episodes. That's not this. This is quieter — and honestly, scarier.

Think about it like this. Every media operation has a vault, and a map to the
vault — what footage exists, where it lives, who can touch it. If I'm an attacker,
give me the map and the keys, and the vault is a conversation we have later.
That's exactly the system that got hit.

## Slide 3 — What CatDV is (1:35–2:15)

The product is CatDV, from Quantum. It's media asset management software — MAM,
in industry speak. Broadcasters, studios, sports teams, newsrooms — anybody
sitting on a mountain of video they need to find, organize, and share.

CatDV Server is the backend. It holds the catalogue, the user accounts, the
configuration, and it sits right next to the storage where the media lives. So
understand what's at stake: not one file — the whole library's index, plus the
list of who's allowed in. Crown jewel. Period.

## Slide 4 — What happened (2:15–3:00)

Here's what Quantum confirmed. In December 2026, at a real customer running
CatDV Server 10.8.0 — unnamed, and I'm not going to guess — attackers got in
through two previously unknown flaws. Zero-days.

And look at how. They didn't steal a password. They didn't phish anybody. They
**created their own administrator accounts**, signed in like they belonged there,
then used the reporting function to write files to the server underneath. [pause]
Quantum says no confirmed evidence of data deleted or corrupted. But let's not
kid ourselves about what admin access plus file write means.

## Slide 5 — Flaw one: the open door (3:00–3:55)

Flaw number one is CVE-2026-156441. CVSS 9.1. Critical. And the category tells the
whole story: missing authentication for a critical function.

Here's the thing. Creating an account — especially an **administrator** — is
about the most sensitive thing a system does. That function is supposed to ask:
who are you, and are you allowed? Before version 10.8.1, CatDV Server basically
didn't ask. Reach it over the network, and you could register yourself an account,
all the way up to admin. No login required.

Sit with that. We talk all course about securing accounts — strong passwords,
two-factor, all of it matters. But none of it matters if the front desk prints
you an "admin" badge because you asked nicely.

## Slide 6 — Flaw two: the inside job (3:55–4:55)

Now flaw number two, CVE-2026-156442, rated 7.7, high severity. This one's a SQL
injection in the reporting functionality.

Quick refresher, how I'd explain it to my team: the app talks to its database in
SQL. Glue what a user types straight into that query without neutralizing it, and
the user stops being a user — they start writing your queries. That's SQL
injection, CWE-89, one of the oldest tricks in the book. It still works because
people still ship it.

On its own, this flaw needs a highly privileged account. Normally, real barrier.
But flaw one just handed you that account. So: make yourself admin, log in, bend
the reporting function until it writes files to the server. Now you're not just in
the application. You're on the **host**.

## Slide 7 — The chain (4:55–5:50)

So let's put the whole chain together, because the chain is the lesson.

Step one, reach the server — Quantum's explicit that internet-facing installs
were the urgent ones. Step two, mint your admin. Step three, log in normally; as
far as the app knows, you're legit. Step four, abuse reporting, write files to
the server. From there, per Quantum: unauthorized commands, sensitive system
information, credentials the server can reach, modified configuration.

And here's the part I need you to hear. [pause] Patching does not evict anybody.
You can upgrade to the fixed version and still have the attacker's admin account
sitting right there, smiling at you. The patch closes the door. It does not check
who already walked through it.

## Slide 8 — Timeline (5:50–6:40)

Now the timeline, because this part is a lesson all by itself.

Quantum shipped the fix, 10.8.1, in early December, and called it a mandatory
security update. The CVE records weren't published until December 21st. CISA added
both flaws to its Known Exploited Vulnerabilities catalog on December 23rd — the
federal list that says, no, this is really being exploited, right now — deadline
December 26th for federal agencies. Three days. That's how CISA talks when it's
serious.

But notice: the patch existed about two weeks before the loud warning. If your
rule is "we patch when it makes the news," you were exposed that whole time, fix
sitting right there.

## Slide 9 — Course mapping (6:40–7:20)

So how does this tie back to the course? Honestly, it touches almost everything.

Securing Accounts — flaw one: account creation with no authentication, an
accounts failure at the root. Securing Software — flaw two: SQL injection, input
that wasn't neutralized, queries that should've been parameterized. Securing
Systems — the chain ends on the host: file write, commands, credentials. Securing
Data — that catalogue, configuration, those credentials are worth stealing even
if you never touch one video file.

One incident, four course topics. Not exotic. The fundamentals, failing in public.

## Slide 10 — Recommendations and close (7:20–8:45)

So how do we not end up here? Let me give you the list I'd give my own team.

One: patch immediately, 10.8.1 or later. Can't patch today? Quantum's own
workaround was take the server offline. When the vendor says that, believe them.
Two: after patching, audit every account, especially admins. Nobody on your team
created it? It's not yours. Check logs, check for files that shouldn't be there.
Three: keep systems like this off the public internet — VPN, segmentation, only
the access the workflow needs. Four: authenticate and authorize every critical
function, server-side, every time. Account creation above all. Five: parameterized
queries, least-privilege database accounts, run the service as a non-system user,
so one bent query can't become a host compromise. Six: monitor. A new admin at
three in the morning should page somebody.

I'll close with this. In media, we protect the content like gold — it is. But the
catalogue and the keys deserve that same energy. Because the attacker didn't break
down the vault door. [pause] The system just made them a key.

I'm Joshua Jordan. Thank you for watching.
