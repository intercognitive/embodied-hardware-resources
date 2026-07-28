# Contributing

These lists get better every time someone adds something they know. The bar is intentionally low — if you've bought, used, or researched a piece of embodied hardware, you know something worth adding.

## Quick Start

1. **Fork** this repo
2. **Edit** the relevant file — add a row to the table
3. **Commit** with a clear message (e.g., `add Unitree Go2 battery specs`)
4. **Open a PR**

That's it. You don't need to fill every column. `TBD` is an acceptable entry.

## What Belongs Here

- Robot SDKs from manufacturers that actually ship robots
- Community adapters and abstractions that make robots agent-friendly
- Co-embodiment working drafts and proposals (link to the [co-embodiment repo](https://github.com/intercognitive/co-embodiment), don't duplicate)
- Data collection equipment used by real embodied AI teams
- Actuators, grippers, hands, and arms you can actually buy
- Battery specs, sourcing, and shipping experience
- Prices — both domestic Chinese (CNY) and export/international (USD), where you know them

## What Doesn't Belong

- Raw components (servos, motors, PCBs) — Mike's rule: "main machines and main body parts" only
- Vaporware — robots that were announced but never shipped
- NDA-only SDKs we can't link to (mention them as `Contact manufacturer` but don't publish confidential links)
- Opinion pieces, reviews, or rankings — just the facts
- Promotional content — if you work for a manufacturer, disclose it and stick to specs

## File Format

Every list is a markdown file with tables. Keep it simple:

```markdown
| Column A | Column B | Column C |
|----------|----------|----------|
| Value 1  | Value 2  | Value 3  |
```

- Sort alphabetically within each table (by manufacturer, then product)
- Use `TBD` for unknown values
- Use `—` for "not applicable" (e.g., a US product has no CNY price)
- Link to the actual repo or product page, not a landing page

## Table Schemas

### Robot SDKs

`Robot | Manufacturer | Form Factor | SDK / Repo | Language | ROS Support | Ships To | Notes`

### Community Adapters

`Project | Author / Org | Covers | Repo | Status | Notes`

### Co-Embodiment Drafts

`Draft | Topic | Repo | Status`

### Data Collection / Actuators

`Product | Type | Manufacturer | Buy Link | Price (CNY) | Price (USD) | Ships To | [use-case-specific column] | Notes`

### Batteries

`Robot | Manufacturer | Battery Model | Voltage | Capacity | Chemistry | Swappable | Spare Price | Where to Buy | Notes`

## Price Guidelines

- **CNY prices:** what someone pays buying domestically in China (Taobao, JD, direct from manufacturer)
- **USD prices:** what someone pays buying internationally (manufacturer's export price, distributor, or Amazon)
- **"Contact sales":** when pricing isn't public — this is useful information by itself
- **Add a date** if the price is time-sensitive (e.g., `~$350 (Jul 2026)`)
- If you only know one side of the price, that's fine. Someone else will add the other.

## Getting Help

- Open an issue if you're not sure where something belongs
- Ask in the Intercognitive Foundation chat
- Nils: *"Even if it's just here are three, it's already a good start."* Don't overthink it.

## Code of Conduct

Be helpful. Disclose conflicts. Don't spam. These lists help people do real work with real robots — keep it practical.
