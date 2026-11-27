<img src="assets/cover.png" alt="pmm-launch-kit: positioning first, every other launch doc follows from it" width="100%">

# pmm-launch-kit

A Claude skill that turns messy product notes into a set of launch docs that all say the same thing.

You give it a deck, a website, call notes or a brain dump. It writes the **positioning first** and checks it with you. Then it builds everything else from that one page.

## How it works

```mermaid
flowchart LR
    A[Your notes, deck or site] --> B[Positioning]
    B --> C{You confirm}
    C -- needs changes --> B
    C -- looks right --> D[Messaging house]
    C --> E[Launch brief]
    C --> F[Battlecard]
    C --> G[FAQ]
    D & E & F & G --> H[Consistency check]
```

| Doc | Who reads it |
|---|---|
| Positioning | You, before anything else |
| Messaging house | Anyone writing copy |
| Launch brief | The internal team and leadership |
| Battlecard | Sales |
| FAQ | Sales, support, the website |

## Why positioning first

Launch docs usually get written by different people at different times. The website says one thing, the sales deck says another, the press release says a third. Here, every doc traces back to one page you've already approved.

## What it won't do

- Make up metrics, customers or quotes. Anything without proof gets a `[NEEDS PROOF]` tag.
- Use words like "seamless", "robust" or "game-changing".
- Fake traction for a product that hasn't launched.

## Try it

Once it's installed, ask Claude something like:

> We're launching our product next quarter. Here are my notes. Build the launch kit.

## Install

**No code (Claude.ai or the Claude app)**
1. Click the green **Code** button at the top of this page, then **Download ZIP**.
2. In Claude, go to **Settings > Capabilities > Skills** and upload the ZIP.
3. Start a new chat and ask for a launch kit.

**Claude Code**
```bash
git clone https://github.com/iamandresrodri/pmm-launch-kit ~/.claude/skills/pmm-launch-kit
```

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

MIT. Use it, fork it, change it. If you improve a template, a pull request is welcome.

Made by [Andres Rodriguez](https://github.com/iamandresrodri), product marketer in Montreal.
