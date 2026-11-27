# pmm-launch-kit

A Claude skill that turns messy product notes into a launch doc set that all says the same thing.

Give it a deck, a website, call notes or a brain dump. It writes the **positioning first**, checks it with you, then builds the rest of the set from it:

- Positioning (one page)
- Messaging house
- Launch brief
- Sales battlecard
- FAQ

## Why positioning first

The most common launch problem I've seen isn't bad writing. It's five documents that each describe the product a little differently. Sales says one thing, the website says another, the press release says a third. This skill makes every document trace back to one confirmed source.

## What it won't do

- Invent metrics, customers or quotes. Anything unproven gets a `[NEEDS PROOF]` tag.
- Use buzzwords like "seamless" or "game-changing".
- Fake traction for a product that hasn't launched yet.

## Install

**Claude Code:** clone into your skills folder.

```bash
git clone https://github.com/iamandresrodri/pmm-launch-kit ~/.claude/skills/pmm-launch-kit
```

**Claude.ai:** download this repo as a zip and upload it under Settings > Capabilities > Skills.

Then ask: *"We're launching [product] next quarter. Here are my notes. Build the launch kit."*

## What's inside

```
pmm-launch-kit/
├── SKILL.md              # Instructions for Claude
└── templates/
    ├── positioning.md
    ├── messaging-house.md
    ├── launch-brief.md
    ├── battlecard.md
    └── faq.md
```

## License

MIT. Use it, fork it, change it.
