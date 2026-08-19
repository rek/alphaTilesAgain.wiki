# AlphaTiles: where the Cantonese app stands against your goals

**19 August 2026 · Scope: Cantonese (yue) only · Prepared for stakeholder review**

We reviewed every goal and scope item you sent against what is actually built. The short version: the game engine is well ahead of the Cantonese content. Most of what you asked for already exists in code and is waiting on a configuration file and some recordings.

---

## The headline

| | |
|---|---|
| **19** | game mechanics built and tested |
| **3** | of those switched on for Cantonese |
| **11** | playable games in the app today |
| **2** | scope items with nothing built yet |

**The engine is far ahead of the Cantonese pack.** Nineteen distinct game mechanics are finished — picture matching, memory, word search, a Wordle-style character game, listening bingo, stroke tracing and more. The Cantonese language pack currently switches on three of them, giving eleven playable games.

Turning on the rest is largely a content job, not an engineering one: adding rows to a spreadsheet-like file in the language pack. That means several of your scope items can be delivered quickly, and the real remaining work is narrower than the goal list suggests.

---

## Your scopes, item by item

Eight scope items. Four are essentially built and waiting on configuration, two are partly there, two do not exist yet.

### Picture matching games, various formats — *Built, not switched on*

Four mechanics ready: a memory/pairs game, a word-and-image scatter game, a pick-the-word-from-the-picture game, and a configurable multiple-choice game. None are switched on for Cantonese. You have 129 word images covering the 122-word list, so the content is there.

### Character matching games, various formats — *Built, not switched on*

Six mechanics ready: a Wordle-style guessing game, build-the-word, syllable segmentation, a word-search grid, find-the-missing-character, and a character-scanning game. None switched on for Cantonese.

### Character & picture audio games — *Partly on*

The multiple-choice listening game is live (5 of the 11 games). Also ready but off: a listening bingo game, a sliding-tile game, and three browse-and-listen reference screens. Audio coverage is strong — 165 syllable, 125 word and 190 character recordings.

### Writing practice — *Live, but blocked*

Stroke-order tracing ships today across 3 games with 164 characters of stroke data. Two problems: it plays the **wrong audio** — trace 女 and you hear the full phrase for "daughter" rather than the character — and a licensing question on the stroke data is unresolved and blocks public release.

### Comment / feedback page — *Not built*

Nothing exists. The only route for a user to report anything is a developer link buried in the About screen. Needs design and a decision on where the comments go.

### Index page linking to games — *Needs a decision*

There is a menu, but it shows games as unlabelled coloured squares in a grid — inherited from the original app. It works, but it is not a browsable index with names. We need your call on whether this meets the intent.

### Introduction for teachers & self-learners — *Shell only*

An About screen and a Resources screen both exist and work — but the Cantonese resources list is completely empty, so the Resources screen shows nothing. A first-launch walkthrough is specified but not built.

### Self tests — *Not built*

Nothing exists. Games score points, but there is no assessment mode and no results view. Needs design before any code — see Q3.

---

## Your goals, item by item

The teaching goals are in good shape. The two structural goals — audience levels and live content updates — are where the genuine design work sits.

| Goal | State | Detail |
|---|---|---|
| Interactive, including writing practice | Nearly there | Delivered, pending the audio fix and the licensing sign-off on stroke data. |
| **Two levels — children and adults** | **Not designed** | There is no notion of audience anywhere in the app. Content difficulty stages and per-game difficulty settings exist, but nothing splits the experience by who is using it. **This is the largest open design question in your list** — see Q1. |
| Reading / hearing / writing / memorising | Covered | All four learning modes have a finished mechanic. Memorising (the pairs game) is among those not yet switched on. |
| Easy to difficult progression | Mechanism only | The machinery exists — content is tagged by stage, and each game has a difficulty setting. What is missing is the curriculum itself: someone deciding the Cantonese running order. Currently the 11 games are in a hand-set order. |
| Adult content with daily useful phrases | Content gap | The word list is 122 single words with no phrases. This needs writing and recording by your team — see Q2. |
| Cross-platform app | At risk | The app builds for iPhone, Android and web from one codebase. However, an open report says *the game does not work on iPhone* and we have not yet reproduced it. Browser support also has known gaps. See Q6. |
| Content modifiable in response to users | Rebuild required | Content lives in editable text files, so changes are easy to make — but today they require a new app build and a store release. Delivering content updates over the internet is specified but not built. See Q5. |
| Monitor downloads and time in app | Groundwork done | The measurement plumbing is written throughout the app but is not connected to any analytics service — currently it records nothing. Connecting it is well-specified work. Download numbers come from the App Store and Play Store consoles directly. |

---

## Proposed work, as GitHub issues

Fourteen issues, grouped by what kind of work they are. The first group is deliberately first: it is cheap, needs no engineering design, and delivers three of your scope items.

### Content & configuration — no engineering

*Unblocks three scope items by editing the language pack. The mechanics are already built and tested.*

1. **Switch on picture-matching games for Cantonese** — add pairs, scatter and picture-to-word games to the pack's game list. Images already exist.
2. **Switch on character-matching games for Cantonese** — add build-the-word, syllable segmentation, the Wordle-style game and find-the-missing-character.
3. **Switch on the remaining audio games for Cantonese** — add listening bingo, the sliding-tile game and the browse-and-listen reference screens.
4. **Populate the Resources list** — it is currently empty, which leaves the teacher and self-learner screen blank.
5. **Author adult daily-phrase content** — new words, phrases and recordings. Needs your team; blocks the adult track.

### New features — design needed first

*These do not exist in any form. Each needs a decision from you before we can estimate.*

6. **Feedback and comment page** — depends on where comments should be delivered (Q4).
7. **Self-test mode and results** — depends on whether tests are graded and reported (Q3).
8. **Children / adult audience split** — the structural question in your goal list. Touches the menu, the player profile and the curriculum (Q1).
9. **Named game index page** — only if the current coloured-door menu is not sufficient (Q7).

### Finishing work already in progress

*Started or fully specified; needs completing or unblocking.*

10. **Fix the writing-practice audio** — play the character, not the phrase containing it. Your replacement recordings are already in hand.
11. **Resolve stroke-data licensing** — currently unowned and blocking public release of the writing game.
12. **Investigate the iPhone report** — not yet reproduced; threatens the cross-platform goal.
13. **Connect analytics for usage and time in app** — plumbing is written; needs connecting to a service.
14. **Content updates over the internet** — removes the app-store round trip for content changes (Q5).

---

## What we need from you

These block work rather than merely informing it. Q1 is the one that shapes the most.

**Q1. What does "two levels, children and adults" mean in the app?**
Separate sections chosen at first launch? The same games with different word lists? A different set of games entirely? Should a child ever be able to reach adult content, and vice versa? This decision affects the menu, the saved profile and the whole curriculum, so we would rather decide it once than retrofit it.

**Q2. Who writes and records the adult daily phrases?**
The word list today is 122 single words. Phrases need writing, translating and recording by a native speaker. Nothing on the adult track can be built until we know the shape and volume of that content.

**Q3. What is a "self test"?**
Is it graded with a score the learner sees? Is the result stored and shown to a teacher? Is it a formal assessment, or just untimed practice with no pressure? These produce quite different builds.

**Q4. Where should feedback and comments go?**
There is no server behind this app today. So: an email to a named address, an online form, or something we host? The last option means building and running a backend, which is a materially bigger commitment.

**Q5. How quickly must content changes reach users?**
Today a content change means a new app build and store review — think one to two weeks. Same-day updates are possible but require building a content-delivery mechanism. Which do you need?

**Q6. Which platforms matter for the first release?**
There is an open report that the game does not work on iPhone. If iPhone is essential for launch we should prioritise investigating it now; if Android leads, we can sequence differently.

**Q7. Is the current game menu acceptable as your "index page"?**
It shows games as coloured squares without names — inherited from the original app. We can build a named, browsable list instead, but only if the current one falls short of what you pictured.

**Q8. How many games do you want in total?**
Eleven today; nineteen mechanics are available and each can be configured several ways, so thirty or more is realistic. More games means more content and more testing, so it helps to aim at a number.

**Q9. Who owns the stroke-data licensing decision?**
This is the only item that outright blocks releasing the writing-practice game. It needs a named person, not a team.

---

## What we would do next

- **This week, without needing you:** fix the writing-practice audio, and switch on the picture, character and audio games that are already built.
- **This week, needing a name from you:** start the stroke-data licensing conversation, and get the iPhone report reproduced.
- **Once Q1 and Q3 are answered:** design the children/adult split and the self-test mode. These are the only two items where we cannot estimate until you decide.
- **Ahead of release:** connect analytics and prepare the store listings.

---

*Prepared 19 August 2026 from a review of the codebase, the specification archive and the open issue list. Figures — 19 mechanics, 11 configured games, 122 words, 129 images, 164 stroke characters, 165 syllable recordings — were read directly from the repository, not estimated.*
