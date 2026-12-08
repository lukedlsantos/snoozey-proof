---
name: snoozey-proof
description: >-
  Turn one real result from the brand's proof.md (a case study, a client win, a
  number) into a set of posts: a Reel, a carousel, a story sequence and the
  captions, each opening on the problem the client had and worded exactly the
  way the result may be said. Use when the user says "post about this client",
  "turn this case study into posts", "make content from our results", "proof
  post", "we just shipped X, post it", or picks a result to talk about.
---

# Proof posts

> Works on its own with `snoozey-brand-setup`, which is bundled in this repo. It also names `snoozey-captions`, `snoozey-carousel`, `snoozey-de-slop`, `snoozey-reels`, `snoozey-stories` as optional next steps. Each is a separate install; if one is missing, skip that step and say so in the hand-back.

The best content a service business has is work it already did, and most of
it never gets posted, or gets posted as "Excited to share we launched...!",
which nobody stops for. This turns one result into posts that start with the
problem a viewer recognises as theirs, then show the fix, then the number.

## Before you write

**Research first.** If the brand folder has a `research/` folder, read the newest entries of `research/trends.md` (what people asked and argued about in the last 30 days on Reddit, YouTube and Hacker News) and `research/learnings.md` (which posts got replies this week), plus `facts.md` for what may be said about the person. Use them for angles, hooks and questions, never as facts about the brand, and never quote the people in them.

1. Load the brand: `python3 ~/.claude/skills/snoozey-brand-setup/brand.py path`; read `proof.md`,
   `brand.md` and, if it exists, `log.md`.
2. Pick the result with the user. List what is in `proof.md` with its status
   and whether it has been posted already (check `log.md`). Recommend one: the
   one with a number, proof on hand (a screen recording or a live link), and no
   post yet.
3. A new result that is not in `proof.md` yet goes there first, in the same
   format, before any post is written. Ask how the client may be named.

## The proof set

One result, four pieces that each stand alone. Nobody sees all four, so each
one opens on the problem and lands the number.

| piece | shape | built with |
| --- | --- | --- |
| **Reel** | the problem in the client's words, then the fix on SCREEN, then the number. Formula from: #5 Time Collapse, #6 The Receipt, #13 Before And After, #23 The Statistic, #25 Someone Else's Result | `/snoozey-reels` |
| **Carousel** | cover: the problem. Then the stake, what was done in two or three slides, the `metric` slide, a `quote` if one is approved, the recap, the ask | `/snoozey-carousel` |
| **Stories** | three to five frames: the problem, a screen of the work, the number, a question box ("does this happen at yours?") | `/snoozey-stories` |
| **Captions** | Job A for the Reel, Job B for the carousel | `/snoozey-captions` |

Propose the set as a short outline first. Write each piece when the user picks
it, one at a time, through the skill in the right column.

## Wording rules

These come from `proof.md` and they are not style preferences:

- **Who:** exactly as the "Who" line says. If it says "a 12-person accounting
  firm", that is the whole name, on every slide, caption and alt text.
- **The number:** as written, with its qualifier. "More than \$40,000 (est.)"
  never becomes "\$40,000 saved".
- **Status:** "in progress" results get process posts, never outcome claims.
- **Quotes:** only an approved quote, only on its own client's story, word
  for word.
- **Lines the brand file marks as beyond the facts** stay out.
- **Problem first.** Open on what the client was living with, in their words.
  Never open on the brand ("We built...", "I solve...").

Run `python3 ~/.claude/skills/snoozey-brand-setup/brand.py check` and
`python3 ~/.claude/skills/snoozey-de-slop/facts.py` on every piece. A proof post with a CHANGED or OUT
number is never shown as finished. A never-name
FAIL stops the piece; fix it before showing anything.

## Hand back

```
proof set · 3 → 11 referrals a month · a 12-person accounting firm
  reel        #23 The Statistic · "Three referrals a month. Then eleven."
  carousel    8 slides: problem, stake, 3 steps, 3 → 11, recap, ask
  stories     4 frames, question box on frame 4
  checks      every piece: brand check pass
  not used    client name (never-name), lines beyond the facts

Which first? Say "reel", "carousel" or "stories".
```

On "yes" to a piece, log it in `log.md` with the result's name, so the next
plan does not repeat it inside a fortnight.
