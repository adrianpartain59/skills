# Free Claude Code skills

Every skill I've built and made public, in one place. All free, all MIT.
By [Adrian Partain](https://partain.dev).

| Skill | What it does | Repo |
| --- | --- | --- |
| **Tenfold** | Ten real, on-brand variations of any app screen, web page or paywall as mockups on localhost. Pick one, iterate, then build it. | [adrianpartain59/tenfold](https://github.com/adrianpartain59/tenfold) |
| **Brand-first design** | Makes a vibecoded app screen look designed in six steps that run through your brand identity: strip the decoration, name and logo at the top, one brand colour, one hero, a material, the logo's shape reused. Before and after side by side. | [adrianpartain59/brand-first](https://github.com/adrianpartain59/brand-first) |
| **Reel Editor** | Raw talking-head phone takes to finished Reels, TikToks and Shorts: cuts to the speech, word-synced captions, graphics on the word, sound, music and a QA pass. Runs locally. | [adrianpartain59/reel-editor](https://github.com/adrianpartain59/reel-editor) |
| **Headshots** | Professional headshots from ordinary photos that still look exactly like the person: grading, studio relight, framing, outfits, white and brand-colour finals. | [adrianpartain59/headshots](https://github.com/adrianpartain59/headshots) |
| **SEO Strategist** | An SEO + AI-answer (GEO) agency: researches your site and competitors, then delivers a keyword strategy sheet, a ready-to-paste plan for every page and a local review site. | [adrianpartain59/seo-strategist](https://github.com/adrianpartain59/seo-strategist) |

## Install

Add this repo once as a marketplace, then install whichever skills you want:

```
claude plugin marketplace add adrianpartain59/skills
claude plugin install tenfold@adrian-skills
claude plugin install brand-first@adrian-skills
claude plugin install reel-editor@adrian-skills
claude plugin install headshots@adrian-skills
claude plugin install seo-strategist@adrian-skills
```

Inside a Claude Code session the same commands work as `/plugin marketplace add …` and `/plugin install …`.

Prefer plain skills? Clone any repo above and copy its `skills/<name>/` folder into `~/.claude/skills/`.
Each repo's README covers setup (some skills need ffmpeg or an API key).
