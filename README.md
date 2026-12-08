# snoozey-proof

**Turn one real result into a Reel, a carousel, stories and captions that open on the client's problem and land the number.**

A skill for [Claude Code](https://claude.com/claude-code), by [snoozey](https://snoozeyai.com).

## Who it is for

Service businesses that have done good work and never post it.

## What it does

- Lists the results in your `proof.md`, with their status, and recommends one that has a number and proof on hand.
- Proposes a proof set: a Reel, a carousel, a story sequence and captions, each opening on the problem.
- Words every piece the way `proof.md` allows: who, the number with its qualifier, the status.
- Keeps "in progress" work as process posts, never outcome claims.
- Checks every piece against your never-name list before you see it.

## What you get

- `snoozey-proof`: the skill.
- `snoozey-brand-setup`: the setup skill and its `proof.md` template.

`snoozey-brand-setup` is bundled so this skill works on its own. It is the same copy in every snoozey Instagram repo, so installing several is safe.

## Install

```bash
git clone https://github.com/lukedlsantos/snoozey-proof.git
cp -R snoozey-proof/skills/* ~/.claude/skills/
```

Or copy the folders inside `skills/` into `~/.claude/skills/` by hand. Start a new Claude Code session, then say "set up my brand". `snoozey-brand-setup` asks three short batches of questions and writes a brand folder under `~/.claude/snoozey-brands/`. Every snoozey Instagram skill reads that same folder, so you set it up once.

## Requirements

- Nothing to install. Instructions only.

## Optional keys

None. No key is needed and nothing here calls a paid service.

## Works well with

This skill names these skills as optional next steps. Each is a separate install, and this one works without them:

- [snoozey-captions](https://github.com/lukedlsantos/snoozey-captions)
- [snoozey-carousel](https://github.com/lukedlsantos/snoozey-carousel)
- [snoozey-de-slop](https://github.com/lukedlsantos/snoozey-de-slop)
- [snoozey-reels](https://github.com/lukedlsantos/snoozey-reels)
- [snoozey-stories](https://github.com/lukedlsantos/snoozey-stories)

## What it will not do

It never posts, schedules, follows, likes or messages anyone. Every skill ends in text or files you use yourself. A number that is not in your brand folder does not get used.

## More snoozey skills

**Websites**: [snoozey-design](https://github.com/lukedlsantos/snoozey-design), [snoozey-website-samples](https://github.com/lukedlsantos/snoozey-website-samples), [snoozey-quiet-minimal](https://github.com/lukedlsantos/snoozey-quiet-minimal), [snoozey-showcase-video](https://github.com/lukedlsantos/snoozey-showcase-video), [snoozey-seo](https://github.com/lukedlsantos/snoozey-seo), [snoozey-docs](https://github.com/lukedlsantos/snoozey-docs)

**Instagram content**: [snoozey-reels](https://github.com/lukedlsantos/snoozey-reels), [snoozey-carousel](https://github.com/lukedlsantos/snoozey-carousel), [snoozey-captions](https://github.com/lukedlsantos/snoozey-captions), [snoozey-stories](https://github.com/lukedlsantos/snoozey-stories), [snoozey-engage](https://github.com/lukedlsantos/snoozey-engage), [snoozey-repurpose](https://github.com/lukedlsantos/snoozey-repurpose), [snoozey-content-plan](https://github.com/lukedlsantos/snoozey-content-plan), [snoozey-profile-audit](https://github.com/lukedlsantos/snoozey-profile-audit), [snoozey-scout](https://github.com/lukedlsantos/snoozey-scout), [snoozey-review](https://github.com/lukedlsantos/snoozey-review), [snoozey-de-slop](https://github.com/lukedlsantos/snoozey-de-slop)

**Sales and video**: [snoozey-gtm](https://github.com/lukedlsantos/snoozey-gtm), [snoozey-capcut-editor](https://github.com/lukedlsantos/snoozey-capcut-editor)

**Also**: [snoozey-reel-copy](https://github.com/lukedlsantos/snoozey-reel-copy), [reanimate-snoozey](https://github.com/lukedlsantos/reanimate-snoozey), [snoozey-humanizer](https://github.com/lukedlsantos/snoozey-humanizer)

## Credits and licence

Built on Jake Schincariol's MIT-licensed `instagram-agent-skill`. See `NOTICE.md`.

MIT. See `LICENSE`.
