# LinkedIn writing skills

Eleven skills for drafting LinkedIn posts, comments, replies, carousels, DMs, weekly plans, profile copy, and audits, plus a local humanizer. They write copy only. They do not publish, schedule, or connect any social account.

This is a maintained fork of [postzen-dev/linkedin-agent-skill](https://github.com/postzen-dev/linkedin-agent-skill), itself a fork of Jake Schincariol's [linkedin-agent-skill](https://github.com/Jakeschincariol/linkedin-agent-skill) (MIT).

## Why this fork

The PostZen layer was removed on purpose:

- A third party would hold LinkedIn tokens.
- Publishing only reached personal profiles, not company pages.
- Mentions went out as plain `@text`, not clickable LinkedIn tags.

Skills here stop at a copy-ready block. Publishing happens through your existing approved path, after an explicit yes to the exact text. Do not register a third-party posting MCP or API, do not request LinkedIn cookies, passwords, or tokens, and do not send draft text to an external writing or publishing service.

## Install

Paste this into Claude or Codex:

```text
https://github.com/nimit2801/linkedin-agent-skill

Install these writing skills, then confirm /li-post works. Do not register a third-party publishing server.
```

Or copy the skills yourself:

```bash
git clone https://github.com/nimit2801/linkedin-agent-skill.git
cp -r linkedin-agent-skill/skills/li-* ~/.claude/skills/
```

Project-local instead of global: copy the same folders into your repo's `.claude/skills/`. No Claude Code at all? Paste any single `SKILL.md` at the top of a chat and it runs as a mode. You lose the two Python tools, which are most of the point of `/li-human`, but the rest works.

Spend ten minutes on `templates/voice.md`. Copy it to `~/.linkedin-agent/voice.md` and fill it in, or paste three of your own posts into Claude and say "write my voice.md from these". Every skill reads that file. Skip it and everything comes out sounding like everyone else.

## The eleven skills

| Command | What it does |
| --- | --- |
| `/li-post` | One idea into a post. Three hook options from [21 formulas](skills/li-post/hooks.json), one full draft, humanized before you see it. |
| `/li-comment` | Comments on other people's posts. Nine types, picked by what the post actually is. Never "Great post!". |
| `/li-reply` | The thread under your own post. Sorts every comment into lead / substance / peer / support / noise, then writes in that order. |
| `/li-profile` | Scores your profile against a [12-part rubric](skills/li-profile/rubric.json) out of 100, then rewrites in fix-first order. |
| `/li-plan` | The week: what to post, when, and the 10 people to engage with. Writes `~/.linkedin-agent/plan.md`. |
| `/li-human` | The humanizer. Two scripts that actually run. See below. |
| `/li-carousel` | Document posts. Slide-by-slide copy, the cover that earns the swipe, and the PDF. |
| `/li-repurpose` | One video, newsletter or transcript into a week of posts that each stand alone. |
| `/li-dm` | The 200-character invite note, the first message, and the two follow-ups. Two. |
| `/li-inbox` | Triages the inbox into lead / recruiter / peer / ask / spam, and names the tell that gave a sequence away. |
| `/li-audit` | Post-mortem on what you have published. Ranks by engagement rate and reach multiple, not impressions. |

**Copy rules that apply across the writing skills:**

- Named people and companies must be real clickable LinkedIn tags, never plain `@text`, and never an invented profile. If the posting path cannot resolve tags, say so and leave names as written.
- A blank line between every paragraph.
- At most three hashtags, on their own last line.
- Supporting links go in the first comment, unless the post is a video, clip, or livestream that needs the URL in-feed.

## The humanizer

`/li-human` ships two Python scripts with no dependencies. They run on your machine, on your text, and nothing is uploaded.

```bash
python3 humanize.py draft.txt --report      # clean it, show every change
python3 detect.py draft.txt                  # score it, five checks
python3 detect.py before.txt after.txt       # prove the delta
```

The cleaner handles:

- **Invisible characters:** zero-width spaces and joiners, word joiners, soft hyphens, byte-order marks, Unicode tag characters, non-breaking and narrow spaces. Your keyboard doesn't type these. They survive copy-paste and don't show in any editor.
- **Typography:** em dashes to commas, en dashes to hyphens, curly quotes to straight quotes, ellipses to three dots.
- **Stock wording:** 113 words and phrases swapped for plain English ("delve", "leverage", "robust", "testament to", "in today's fast-paced world", "let that sink in"), with capitalisation kept and URLs left alone. Edit the list in [`slop.json`](skills/li-human/slop.json).

The detector flags sentence shapes that need a rewrite: "It's not just X, it's Y", rule-of-three triads, one-word rhetorical questions, hashtag walls, reflex engagement bait, and uniform sentence length. It flags them rather than fixing them, because changing the shape of a sentence takes judgement a regex doesn't have.

The five checks, scored 0 to 100, higher is more human:

| Check | What it measures |
| --- | --- |
| BURSTINESS | sentence-length variation. Models write even. |
| SPECIFICITY | numbers, names and concrete markers per 100 words |
| SLOP DENSITY | lexicon hits per 100 words |
| FINGERPRINT | invisible characters, em dashes, curly quotes per 1,000 |
| VOICE | contractions, person, structural tells |

The verdict weights the mean at 60% and the **weakest single check** at 40%, because a detector only needs one signal to fire.

A deliberately terrible draft scored:

```text
  BURSTINESS    ##################......  73.0
  SPECIFICITY   ######################## 100.0
  SLOP DENSITY  ........................   0.0    19 stock terms, 24.1 per 100 words
  FINGERPRINT   ........................   0.0    1 invisible, 1 em dash, 3 curly quote
  VOICE         ########................  33.3    3 structural tells
  ------------------------------------------------------------
  HUMAN SCORE   ######..................  24.8   FLAGGED
```

After `humanize.py`, with the flagged structures still unrewritten:

```text
  HUMAN SCORE   #################.......  69.7   REVIEW    (+44.9)
```

The last stretch to PASS is the rewrite the script leaves to you.

## The fine print

**The five checks are local heuristics, not detector APIs.** They are modelled on the signals public detectors look for, and they run entirely on your machine. They are not GPTZero, Originality, Copyleaks, Winston or Turnitin, they don't call those services, and they can't promise their verdicts. Fixing what they measure tends to move those numbers, because both are measuring the same underlying things. That is the whole claim. Nobody can honestly sell "undetectable".

**The invisible-character pass is real and narrow.** It removes the zero-width and format characters that end up in generated text and survive a copy-paste. That is a genuine, checkable fingerprint.

**Nothing here fabricates.** No invented metrics, clients or outcomes go out under your name. If a draft needs a number you haven't given, it comes back with `{{your number}}` in it and a flag, every time.

**No browser automation.** Nothing here drives the LinkedIn site with a browser or scrapes it, which [LinkedIn's User Agreement](https://www.linkedin.com/legal/user-agreement) prohibits. Skills write copy; you (or your existing approved posting path) publish it after an explicit yes.

## Files

```text
skills/li-post/hooks.json        21 hook formulas: template, example, what it is for, how it gets ruined
skills/li-human/slop.json        the lexicon: 113 terms, 17 invisible classes, 11 structural tells
skills/li-human/humanize.py      the three cleaning passes
skills/li-human/detect.py        the five-check panel
skills/li-profile/rubric.json    the 100-point profile score
templates/voice.md               your voice profile. Fill this in first.
```

## Credits

Writing and humanizer skills are from Jake Schincariol's [linkedin-agent-skill](https://github.com/Jakeschincariol/linkedin-agent-skill), licensed under MIT.

This repository is adapted from the PostZen fork at [postzen-dev/linkedin-agent-skill](https://github.com/postzen-dev/linkedin-agent-skill). The PostZen MCP publishing layer, plugin manifests, and third-party account requirements have been removed. See [LICENSE](LICENSE).

## License

MIT.
