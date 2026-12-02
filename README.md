# meta-campaign-proposal-check

Four questions to answer before launching any new campaign or ad set, plus pacing rules for sale weeks.

A Claude Code skill. It is part of [cosmisk-skills](https://github.com/vishant-art/cosmisk-skills), a set of skills for running Meta ads for D2C brands. The lessons come from Smashed, our performance marketing agency. Published by [Cosmisk](https://cosmisk.com).

## Install

```bash
git clone https://github.com/vishant-art/meta-campaign-proposal-check ~/.claude/skills/meta-campaign-proposal-check
```

Start a new Claude Code session and the skill loads. To use it in one project only, clone it into that project's `.claude/skills/` folder.

## Needs

Nothing to install. The skill is a written method; it runs no scripts and makes no API calls.

- Your last 7 and 3 days of ad set spend, purchases and store sales for the campaigns the new one would sit beside.

## First run

In Claude Code, say "check this proposal: a new CBO with our 6 best ads for the sale weekend at 1,00,000 a day".

You should get the four answers written out (why, expected spend and purchases with their base, kill and scale rules with check times, and whether a budget change, cap change or new ad set would do instead), then a decision: build, build smaller, or drop.

## Inside

- `SKILL.md`: the method and the rules, with the reason for each.

## Use with care

Read the rules in SKILL.md before letting Claude change a live ad account. Start with dry runs and check every change it reports. Example numbers are labelled as examples. Nothing here promises a result.

## Licence

MIT. See [LICENSE](LICENSE).
