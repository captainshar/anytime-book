# Review: Area 10 — Fun, Rest, and Being You

Area 10 was the first Area through the editorial method (`sources/EDITORIAL.md`, `/develop`), on 2026-11-12. All four Topics are rebuilt and still `status: draft`. Briefs are in `sources/briefs/10.*.yml`, vetting in `sources/resources/10.*.yml`, and the quotes behind the new teaching text in `sources/claims/10.2.yml`, `10.3.yml`, and `10.4.yml`.

The original drafting notes from 2026-10-04 are folded in below where they still apply.

## Where the four pages stand

| Topic | Stage | Why |
| --- | --- | --- |
| 10.1 Finding What You Enjoy | reader-tested | All 9 questions answered. q9 (a reader whose family still sets the rules) got its own section on 2026-12-15 and tested as answered. |
| 10.2 Resting Without Guilt | reader-tested | All 8 questions answered. q8 ("Is it selfish to rest?") got its own section on 2026-12-15 and tested as answered. |
| 10.3 Swimming and Water Safety | built | One `must` only partly answered: what happens at a lesson and what to wear. No official source exists that we could read. Needs a swim instructor, or Sharon. A second `must` (q9, watching a child) got a section on 2026-12-15 and tested as answered, but three of its lines need an instructor (see below). |
| 10.4 Protecting Yourself | reader-tested | q6 narrowed on 2026-12-12 to what a class teaches, and re-tested as answered. The expert reviews below still stand. |

The checker holds a page at `built` until every `must` question tests as answered. Two pages failing honestly is the method working.

## What changed

| Topic | Before | Now |
| --- | --- | --- |
| 10.1 Finding What You Enjoy | Six places to find activities, two of them gardening. Nothing on how to find out what you like. | Teaches the method (try, notice, repeat, quit freely), why fun can feel wrong, and a menu of free things to try. Six resources: one new (MHA hobbies page), one new backup (national parks), two gardening resources off the page. |
| 10.2 Resting Without Guilt | Nine resource cards and two books. The one practice was at the bottom. | Teaches why stopping feels wrong, what counts as rest, what to do if stillness feels worse, and when tiredness needs a provider. Two primary resources (MedlinePlus Fatigue, MHA Burnout), further reading, and 988 as one line. The sleep app, screening quizzes, and self-compassion exercise now live only on the Topics that own them. |
| 10.3 Swimming and Water Safety | Good finders. Safety advice sat in "Watch out for" and inside one resource. | Safety rules, signs of drowning, reach-or-throw, and the full rip current steps are on the page, each with a Red Cross or Weather Service quote. Adds what a lesson is like and the questions to ask a pool. |
| 10.4 Protecting Yourself | Ten links. A reader had to open five to learn what to do when someone collapses. | Check, call, care; Hands-Only CPR; bleeding; poison; what not to do; a basic kit; what self-defense is and what a good class does. Two new printable Red Cross pages. |

## Sharon should check

### The briefs (two minutes each)

Every reader question in the four briefs is marked `from: editor` except two marked `lived` that came from this file. Nobody has checked them against a real reader. Read `sources/briefs/10.*.yml` and change what's wrong: a wrong `must` question means a wrong page.

On 2026-12-12 Sharon approved four brief fixes:

- **10.1:** added q9, for a reader whose family or faith still sets the rules. The page has no section for it yet, so 10.1 is back at `built`.
- **10.2:** added q8, "Is it selfish to rest?" A fresh reader found it only partly answered: the page says how to rest around people who call it selfish, but not whether it is.
- **10.3:** added q9 (must), for a non-swimmer at the water with a child. The page has only one line on it, so it needs a section sourced to the Red Cross.
- **10.4:** q6 now asks only what a self-defense class teaches, and a fresh reader found it answered, so 10.4 is reader-tested. What to do in the moment stays out on purpose (Part 6 of `STYLE.md`); readers in danger now are sent to 911, the Hotline, and 9.2.

The other 26 guessed questions are still unconfirmed.

On 2026-12-15 the three missing sections were drafted and each tested by fresh readers (page only):

- **10.1:** "If your family or church still sets the rules": answered.
- **10.2:** "Is it selfish to rest?", now under What's going on: answered on the second test.
- **10.3:** "If you're at the water with a child": answered on the second test. Three lines are the editor's, not a source's, and need a swim instructor or Sharon before this page goes live: take the child out before you look away, lift a child out if you're within arm's reach in standing water, and stay where the child can stand (claims c49 to c51). The reader also asked what to do first when alone, what to do in murky water, and whether to go at all with no lifeguard.
- The new Red Cross, Coast Guard, and Mental Health America quotes were read through a web reader, because those sites were blocked for that session. They are logged as `blocked` in the claims files until someone saves the pages and confirms the exact words.

### Values and structure calls

- **Rest Is Resistance (10.2)** is still on the page, now with a plain note that the author is a theologian and the book uses spiritual language. The research pass recommended cutting it for readers wary of anything spiritual. Your call from October is still open.
- **Pete Walker's 4Fs article (10.2)** stays as further reading with an honest note (long, therapy terms, sells books). It is the origin of the page's explanation of why stopping feels dangerous, and it could not be re-read on this pass.
- **10.4 is two Topics on one page.** First aid may belong in Area 6 beside "Is This an Emergency?", leaving 10.4 for self-defense. The page now has two clear halves, but the split is worth deciding.
- **Museums for All (10.1)** is now a backup, below the library and parks, with the site's real terms ($5 or less, up to four people, EBT card plus photo ID).
- **The MHA hobbies page (10.1)** suggests "community or church choirs" and ends with a mental health quiz link. The entry says both.
- **Master Gardener and the Extension finder (10.1)** are off the page. The Extension finder page did not support the old page's sentences about free advice, canning, county offices, or classes. If Extension comes back on any page, those sentences need a source.

### Needs a person in a browser

These official sites refuse scripts, so they were not re-read on this pass. Their details stand as verified on 2026-10-04. Open each one, check the page text against the record, and update `verified_on`. `node scripts/check-resources.mjs --by-hand` prints this list from the records.

| Topic | Site | What to confirm |
| --- | --- | --- |
| 10.1 | careeronestop.org library finder | Still live; "city or ZIP code" search. |
| 10.1 | open.edu (OpenLearn) | The two course names, "Introductory," free, no sign-up to read. |
| 10.3 | ymca.org | "Find Your Y" by ZIP; adult lessons; financial assistance wording. |
| 10.3 | boatingsafety.com (Sea Tow) | "More than 1,500 stations"; the "See the map here" link. |
| 10.3 | cdc.gov | The source of "one-third of US adults can't safely swim the length of a pool." The page credits U.S. Masters Swimming, which states it. |
| 10.4 | cpr.heart.org | Videos, languages, and whether AHA says who Hands-Only CPR is for. The old "adult or teen" wording is off the page. |
| 10.4 | poisonhelp.hrsa.gov | "More than 100 languages." The number, free, and 24/7 were confirmed on MedlinePlus. |

Not reachable from the cloud session at all (not on its allowed list): creativebug.com, pete-walker.com, libbyapp.com, the two book publishers, 988lifeline.org, consumer.ftc.gov. Same treatment.

### Needs an expert

- **DV advocate (10.4):** the note "If someone you live with or depend on is hurting you" and the "Watch out for" list. Already on the list in `README.md`.
- **Clinician or CPR instructor (10.4):** the first aid steps are quoted from the Red Cross and MedlinePlus, but someone qualified should read the page whole. Also: "Babies and children need different steps, which a class teaches" has no quote behind it.
- **A dispatcher, or a person reading 911.gov (10.4):** "What to say when you call 911" has no official source behind it. See the claims log, c06 and c07.
- **Trauma-informed reviewer (10.2, 10.4):** "A habit like this usually loosens with practice," "If relaxing makes you feel worse," and "If you froze when something happened." The page states no mechanism it can't source, but these are the sentences most likely to land wrong.
- **Lawyer (10.4):** Good Samaritan laws and pepper spray laws were left off on purpose. Readers will ask.

### Found along the way, on other pages

- **PTSD Coach (1.5 Sleep, 3.2 Calming Your Body):** both pages say anyone can use it. The VA page read on 2026-11-12 says "The PTSD Coach app was designed for Veterans experiencing symptoms of PTSD" and does not say anyone can. Check before those pages are promoted.
- **Insomnia Coach (1.5):** the VA page lists more cautions than our pages do (restless leg syndrome, night terrors, shift work).
- **MHA screening:** MHA's own pages now point to mhascreening.org, not screening.mhanational.org. 3.4 links the old host.

## Leads to verify

Found by search, not read on an official page. None of these is on a page.

| Topic | Lead | Job it would do | What to check |
| --- | --- | --- | --- |
| 10.1 | A printable "pleasant activities" list from a university or health service (University of Michigan, NHS) | A longer menu of things to try | Date, plain wording, no sales |
| 10.2 | VA Mindfulness Coach app | Free guided rest audio from a government source | The VA page says it is for "Veterans, Service members, and others" but states no cost and no account rule. Check an app store. It is framed as "mindfulness." |
| 10.2 | NCCIH pages on relaxation and meditation safety (nccih.nih.gov) | A tier 1 source for "relaxing can feel worse for some people" | Whether it says so for trauma or anxiety, in words we can quote |
| 10.2 | UCLA Mindful (already on 1.5) | Guided audio | Free, no account, how it frames itself |
| 10.3 | USMS Adult Learn-to-Swim Grants, "Find a Program" | A finder for grant-funded adult lessons | Whether it lists programs and prices |
| 10.3 | Local YMCA modest-swimwear guides | "Can I cover up?" | Each Y sets its own rules; nothing national found. The page gives the question to ask. |
| 10.3 | State park and DNR life jacket loaner programs | Loaners beyond Sea Tow | No national finder found |
| 10.4 | 911.gov | What happens on a 911 call and what to say | Quote it into the claims log |
| 10.4 | IMPACT chapters; rape crisis center and YWCA workshops | An all-gender, trauma-informed self-defense class | No national site. R.A.D. for Men is the only verified men's class. |

## Readers the pages still don't serve

- **No internet, no phone, no transport.** The teaching text on each page is the answer; no offline resource exists for most of these jobs beyond the library and a city pool's front desk.
- **A man, or anyone wary of police, who wants a trauma-informed self-defense class (10.4).** Nothing verified.
- **Someone who needs modest swimwear or women-only swim times (10.3).** Only a script to ask with.

## Hand to Gemini

Paste Block A first, then one of these.

### 10.1 — Free adult classes and "try it once" options

> Topic: Free and very-low-cost places where adults can try a hobby **once, with no commitment and no ID**. Find national programs or national finders for: free library maker spaces and craft or music programs, community college **non-credit** and adult-education enrichment classes (and how to find fee waivers), free museum days, free outdoor programs (for example National Park Service ranger programs, state park "first-timer" programs, and REI-style free clinics that aren't sales pitches), free community choirs or bands, and volunteer-based hobbies (community gardens, animal shelters). For each, say whether ID or proof of address is needed. Include gentle ways to discover what you like if you've never been allowed to choose, and warn about "free class" sales funnels.

### 10.2 — Rest resources that are religion-neutral and current

> Topic: Free, current (2025–2026) writing, audio, and tools that help survivors of high-control religion, abusive homes, or forced labor rest without guilt. They must **not** rely on spiritual or religious framing, and they should come from licensed clinicians or established nonprofits. Include free guided rest or body-scan audio from universities or health systems (for example UCLA Mindful, VA, or NHS), free burnout guides, and plain-language articles on "productivity guilt" and "toxic productivity." For each, note any paid upsell. Flag anything the reader might find triggering for religious-trauma survivors.

### 10.3 — Trauma-informed adult swim lessons, modest swimwear, and women-only swims

> Topic: Adult swimming for very fearful beginners and for people from modest or religious backgrounds. Find: (1) US programs or instructor networks that are explicitly fear-of-water or trauma-informed for adults, with costs; (2) how to find women-only or adults-only swim hours at public pools, and how to ask for them; (3) clear guidance on modest or burkini-style swimwear rules at US public pools and YMCAs; (4) free life-jacket loaner programs besides Sea Tow (state DNR or state parks programs and how to find them). Note costs and any ID or residency requirements, and warn about "drown-proofing" or survival-swim programs that use forced submersion.

### 10.4 — Trauma-informed self-defense for all genders, and how to vet a class

> Topic: Free or low-cost, trauma-informed self-defense and boundary-setting classes in the US that welcome **all genders**, including men who are abuse survivors and people who don't feel safe around police. Find national networks or finders (for example IMPACT programs, Empowerment Self-Defense groups, YWCA programs, and rape-crisis-center workshops) that are currently active in 2026, with cost and who can attend. Give a plain checklist for vetting a self-defense class: signs of fear-based marketing, pressure to buy pepper spray or weapons, long contracts, and touching without consent. Also find free, reputable online boundary-setting or verbal de-escalation lessons.

## Could not verify

| Topic | Resource | Why it was dropped |
|---|---|---|
| 10.1 | Instructables | Its own site wouldn't render for any of my tools (bot/JS wall). Only third parties confirmed ownership and cost. |
| 10.1 | Parks and Rec; Library of Things; library museum passes | These are local, with no national official finder. They stay on the page as "ask" or "search" tips, not resource cards. |
| 10.2 | The Nap Ministry blog | The site is live but the last post was Nov 2024. Replaced with the founder's book. |
| 10.2 | Devon Price Medium essay | Gemini linked a third-party repost. Replaced with the publisher's page. |
| 10.2 | mindfulnessexercises.com | A commercial site that duplicates Self-Compassion.org. |
| 10.2 | Reclamation Collective; Religious Trauma Institute; religiousharmrecovery.com | Off-topic for rest (they belong in 3.6 Finding Meaning Again), and some are vague or private practices. |
| 10.2 | 211; SAMHSA Helpline | Both verified live, but they're covered in other Areas. 988 is kept. |
| 10.3 | Diversity in Aquatics | Its free courses are for parents and caregivers, and its nonprofit status isn't stated on the page. |
| 10.3 | Miracle Swimming | A commercial program with high-cost classes. |
| 10.3 | Gemini's paperwork table (IRS non-filer letter, etc.) | It varies by branch and I didn't check it. Left off. |
| 10.4 | ESD Global (esdglobalselfdefense.org) | The domain is dead (Wix error, 404). Replaced with NWMAF. |
| 10.4 | FEMA CERT / IS-317 | Live, but off-topic. It's volunteer disaster training, and the exam needs a FEMA Student ID. |
| 10.4 | R.A.D. phone 1-888-472-3543 | Not found on rad-systems.com, so not used. |
