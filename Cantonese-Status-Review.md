# AlphaTiles: where the Cantonese app stands against your goals

**19 August 2026 · Scope: Cantonese (yue) only · Prepared for stakeholder review**

We reviewed every goal and scope item you sent against what is actually built. The short version: the game engine is well ahead of the Cantonese content. Most of what you asked for already exists in code and is waiting on a configuration file and some recordings.

This document also records the decisions we have taken on your behalf, so you can correct any of them before we build.

---

## The headline

| | |
|---|---|
| **18** | game mechanics built and tested |
| **3** | of those switched on for Cantonese |
| **11** | playable games in the app today |
| **~20** | games targeted for the first release |

**The engine is far ahead of the Cantonese pack.** Eighteen distinct game mechanics are finished — picture matching, memory, word search, a Wordle-style character game, listening bingo, stroke tracing and more. The Cantonese language pack currently switches on three of them, giving eleven playable games.

Turning on the rest is largely a content job, not an engineering one: adding rows to a spreadsheet-like file in the language pack. That means several of your scope items can be delivered quickly, and the real remaining work is narrower than the goal list suggests.

---

## Your scopes, item by item

Eight scope items. Four are essentially built and waiting on configuration, two are partly there, two do not exist yet.

### Picture matching games, various formats — *Built, not switched on*

Four mechanics ready: a memory/pairs game, a word-and-image scatter game, a pick-the-word-from-the-picture game, and a configurable multiple-choice game. None are switched on for Cantonese. You have 129 word images covering all 121 words, so the content is there.

### Character matching games, various formats — *Built, not switched on*

Six mechanics ready: a Wordle-style guessing game, build-the-word, syllable segmentation, a word-search grid, find-the-missing-character, and a character-scanning game. None switched on for Cantonese.

### Character & picture audio games — *Partly on*

The multiple-choice listening game is live (5 of the 11 games). Also ready but off: a listening bingo game, a sliding-tile game, and three browse-and-listen reference screens. Audio coverage is strong — 165 syllable, 125 word and 190 character recordings.

### Writing practice — *Live, but blocked*

Stroke-order tracing ships today across 3 games with 164 characters of stroke data. The per-character audio fix has **already landed** — tracing 女 now plays 女. One item remains: a licensing question on the stroke data, which is unresolved and blocks public release. It now has an owner (see Decisions).

### Comment / feedback page — *Not built*

Nothing exists. The only route for a user to report anything is a developer link buried in the About screen. **Decided:** feedback opens the device mail app addressed to a monitored address — no server to build or run. One thing we need from you: the contact address in the Cantonese pack is still the placeholder `yue@example.com`.

### Index page linking to games — *Decided, small build*

There is a menu, but it shows games as unlabelled coloured squares in a grid — inherited from the original app. **Decided:** add names to the doors, with a settings toggle to turn names off again for younger learners who do the colour recognition instead. Note this brings a small settings screen with it — the app has no user-facing settings page today.

### Introduction for teachers & self-learners — *Shell only*

An About screen and a Resources screen both exist and work — but the Cantonese resources list is completely empty, so the Resources screen shows nothing. A first-launch walkthrough is specified but not built.

### Self tests — *Not built, now specified*

Nothing exists today. **Decided:** an ungraded self-check — the learner answers a run of questions, sees their own score at the end, and nothing is stored or reported to anyone. No history, no teacher visibility. This is the smallest build and the lowest-pressure design; if you later want progress tracked over time we can add it without redoing the work.

---

## Your goals, item by item

| Goal | State | Detail |
|---|---|---|
| Interactive, including writing practice | Nearly there | Delivered. Only the licensing sign-off on the stroke data remains. |
| **Two levels — children and adults** | **Design agreed, not built** | Nothing in the app splits by audience today. Our recommended approach and an important caution are set out in the next section. |
| Reading / hearing / writing / memorising | Covered | All four learning modes have a finished mechanic. Memorising (the pairs game) is among those not yet switched on. |
| Easy to difficult progression | Mechanism only | The machinery exists — content is tagged by stage, and each game has a difficulty setting. What is missing is the curriculum itself: someone deciding the Cantonese running order. |
| Adult content with daily useful phrases | Content gap | The word list is 121 single words with no phrases. **Decided:** your team writes and records these, as you did for the writing-practice recordings. Nothing on the adult track can start until that content exists. |
| Cross-platform app | On track for Android + web | **Decided:** Android and web browser are the first-release targets. iPhone is deferred — there is an open report that the game does not work there, and we will investigate after launch rather than hold the release. |
| Content modifiable in response to users | Approach decided | **Decided:** over-the-air updates. Content changes reach users in hours without an app-store review, and we avoid building a full content-delivery system. A store release is still needed for changes to the app itself. |
| Monitor downloads and time in app | Groundwork done | The measurement plumbing is written throughout the app but is not connected to any analytics service — currently it records nothing. Connecting it is well-specified work. Download numbers come from the Play Store console directly. |

---

## The children / adult split — recommendation and a caution

This was the largest open question in your goal list, because nothing in the app currently has any notion of who is using it. Four ways to build it:

| Approach | What the user sees | Cost |
|---|---|---|
| **Choose at launch** *(recommended)* | A one-time choice, saved to the profile and changeable later. Each track has its own menu and its own vocabulary. | Largest |
| Same games, different content | One menu, one set of games; only the words differ underneath. | Small |
| Two sections in one menu | A single menu split into two labelled bands, both always visible. | Medium |
| Difficulty only | No audience concept — just an easy track and a harder one, using machinery that already exists. | Smallest |

**We recommend choosing at launch.** It is the only option that lets the two tracks diverge properly — different games, different vocabulary, different pacing — rather than forcing adults and children through the same sequence with the words swapped out.

### The caution

The obvious way to build this is a screen asking "are you a child or an adult?", and the obvious risk follows immediately: an adult beginner is then asked to work through material openly labelled as children's. Reading ability is not age. An adult who reads little is not a child, and being treated as one is the fastest way to lose them — particularly in a class they have chosen to attend.

So we suggest building the split but never surfacing it as a ranking:

- **Name the tracks for their content, not their audience.** Something like *everyday Cantonese* and a playful name for the children's track — not "beginner" and "advanced", and not "children" and "adults".
- **Do not present one as a lower rung of the other.** The two are parallel, not sequential. An adult starting from zero is doing the adult track from its beginning, not the children's track.
- **Keep the underlying characters shared.** The foundational characters are the same for everyone; what differs is the context they appear in — daily phrases and adult imagery on one side, play on the other. This is also why it is affordable: the content overlaps heavily.

We would like your view on the naming before we build, since it is the part that carries the risk.

---

## Proposed work, as GitHub issues

Eighteen issues, grouped by the kind of work. All are now open on GitHub under the [**Cantonese v1** milestone](https://github.com/rek/alphaTilesAgain/milestone/1) — each title below links to its issue. The first group is deliberately first: it is cheap, needs no engineering design, and delivers three of your scope items.

### Content & configuration — no engineering

*Unblocks three scope items by editing the language pack. The mechanics are already built and tested. Target: about 20 games in total.*

1. **[Switch on picture-matching games](https://github.com/rek/alphaTilesAgain/issues/34)** — pairs, scatter and picture-to-word. Images already exist.
2. **[Switch on character-matching games](https://github.com/rek/alphaTilesAgain/issues/35)** — build-the-word, syllable segmentation, the Wordle-style game, find-the-missing-character.
3. **[Switch on the remaining audio games](https://github.com/rek/alphaTilesAgain/issues/36)** — listening bingo, the sliding-tile game, the browse-and-listen screens.
4. **[Add game names to the language pack](https://github.com/rek/alphaTilesAgain/issues/37)** — needed for the labelled menu.
5. **[Populate the Resources list](https://github.com/rek/alphaTilesAgain/issues/38)** — currently empty, which leaves the teacher and self-learner screen blank.
6. **[Replace the placeholder contact address](https://github.com/rek/alphaTilesAgain/issues/39)** — `yue@example.com` is what ships today, and the feedback feature depends on it.
7. **[Author adult daily-phrase content](https://github.com/rek/alphaTilesAgain/issues/40)** — written and recorded by your team. Blocks the adult track.

### New features

8. **[Feedback page](https://github.com/rek/alphaTilesAgain/issues/41)** — opens the device mail app to the contact address.
9. **[Self-test mode](https://github.com/rek/alphaTilesAgain/issues/42)** — ungraded, score shown at the end, nothing stored.
10. **[Children / adult track split](https://github.com/rek/alphaTilesAgain/issues/43)** — design first, per the section above.
11. **[Settings screen with a game-names toggle](https://github.com/rek/alphaTilesAgain/issues/44)** — the app has no settings page today.

### Finishing work already in progress

12. **[Close out the writing-practice audio change](https://github.com/rek/alphaTilesAgain/issues/45)** — the fix has already landed; this is verification and housekeeping.
13. **[Fix missing tracker icons on 10 of 19 game screens](https://github.com/rek/alphaTilesAgain/issues/51)** — found during verification; affects the Thailand games, which are 5 of the 11 live today.
14. **[Resolve stroke-data licensing](https://github.com/rek/alphaTilesAgain/issues/46)** — now owned; blocks release of the writing game until closed.
15. **[Close the browser gaps](https://github.com/rek/alphaTilesAgain/issues/47)** — audio currently stays silent until the user taps something, some layouts overflow, and the app cannot be installed from the browser. **A launch blocker now that web is a first-release target.**
16. **[Set up over-the-air updates](https://github.com/rek/alphaTilesAgain/issues/48)** — so content fixes reach users without a store review.
17. **[Connect analytics](https://github.com/rek/alphaTilesAgain/issues/49)** — for usage and time in app.
18. **[Investigate the iPhone report](https://github.com/rek/alphaTilesAgain/issues/50)** — deferred until after the first release.

---

## Timeline

### How these estimates were made

Rather than guess, we measured how quickly work has actually moved on this codebase. Two comparable pieces of work — the syllable game and the numerals game — each took about **three working days** end to end. The stroke-tracing game, which needed new rendering technology and a third-party component, took roughly four times longer. We have used those two rates: routine work at the observed pace, and anything genuinely new at three to four times that.

Estimates below are in **working days of focused effort**, not calendar time. The conversion to dates depends entirely on how much time is allocated each week, so we have given both.

### By phase

| Phase | Work | Effort |
|---|---|---|
| **1. Quick wins** | Switch on the built games, game names in the pack, contact address, close out the writing-audio change, fix the tracker icons | **8–11 days** |
| **2. Web launch readiness** | Close the browser gaps — audio unlock, layout overflow, installable app (issue 14) | **4–6 days** |
| **3. New features** | Self-test mode, feedback page, settings screen, children/adult split (issues 8–11) | **16–21 days** |
| **4. Release preparation** | Analytics, over-the-air updates, Play Store listing, release QA | **8–11 days** |
| | **Total** | **36–49 days** |

Add a contingency of roughly a quarter for integration, bug-fixing and the QA that always surfaces late, and the realistic figure is **45–60 working days** of focused effort.

### What that means in dates

| Time allocated | First release |
|---|---|
| Full-time (5 days/week) | About 9–12 weeks from start |
| Half-time (2.5 days/week) | About 18–24 weeks from start |

If work resumes at the start of September 2026 on a full-time basis, the first release lands around **mid-November to early December 2026**. At half-time it moves into **February 2027**.

We would rather give you this range than a single date. If you need a fixed commitment, the safe public figure is the top of the range.

### What is not included

- **The adult daily-phrase content.** Your team writes and records this. Until it exists the adult track cannot be built, and the schedule above assumes it arrives before Phase 3.
- **iPhone support.** Deferred by decision; roughly 3–5 further days once investigated.
- **Crash reporting.** Recommended before a public release but not currently in the issue list; about 3 days.
- **Ongoing maintenance** after launch — content updates, bug fixes, store resubmissions.

### What could move the date

- **The stroke-data licensing question.** It blocks the writing-practice game specifically, not the whole release. If it cannot be resolved we would ship without that game and add it later.
- **Switching games on may surface bugs.** The mechanics were built and tested, but several have never run against Chinese characters. The word-search and Wordle-style games are the most likely to need work — this is why Phase 1 carries a range rather than a fixed number.
- **Content arriving late.** The resources list, the contact address and the adult phrases are all waiting on you, and two of them gate features.

---

## Decisions taken

Recorded so you can correct any of them before we build.

| | Decision |
|---|---|
| Two levels | Choose the track at launch; name the tracks for content, not audience. **Your view wanted on naming.** |
| Adult phrases | Your team writes and records them. |
| Self tests | Ungraded self-check. Score shown once, nothing stored, no teacher reporting. |
| Feedback | Opens the device mail app to a monitored address. No server. |
| Content updates | Over-the-air, so changes land in hours rather than after a store review. |
| Platforms | Android and web browser for the first release. iPhone deferred. |
| Index page | Names on the doors, with a settings toggle to hide them. |
| Game count | About 20 for the first release, up from 11. |
| Stroke-data licensing | Owned by the development side; we will close it. |

---

## What happens next

- **Now, without needing you:** switch on the games that are already built, and close the licensing question.
- **Now, because web is a launch target:** fix the browser audio gap — today the app is silent in a browser until the user taps something.
- **Waiting on you:** the adult phrase content, the resources list, a real contact address, and your view on the track naming.
- **Then:** the children/adult split, self tests, the feedback page and the settings screen.
- **Ahead of release:** connect analytics, set up over-the-air updates, prepare the Play Store listing.

---

*Prepared 19 August 2026 from a review of the codebase, the specification archive and the open issue list. Figures — 18 mechanics, 11 configured games, 121 words, 129 images, 164 stroke characters, 165 syllable recordings — were read directly from the repository, not estimated.*
