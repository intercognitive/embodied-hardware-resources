# Embodied Hardware Resources

Curated lists of robot SDKs, data collection equipment, actuators, and batteries — with sourcing info for both Western and Chinese markets. Maintained by the [Intercognitive](https://github.com/intercognitive) Foundation.

> **Why this exists:** Overseas builders struggle to know what robots ship, what SDKs are actually usable, what hardware is available on JD.com/Taobao/RedNote, and how much things really cost. These lists bridge that gap. If you're deploying embodied AI, this is your starting point.

## Quick Links

| List | What's covered |
|---|---|
| [Robot SDKs](robot-sdks.md) | Shipping robots, their SDK repos, community adapters, and co-embodiment working drafts |
| [Data Collection Equipment](data-collection.md) | Cameras, sensors, teleoperation rigs, recording hardware — with prices and buy links |
| [Actuators](actuators.md) | Grippers, hands, arms, and other body parts — with prices and buy links |
| [Batteries](batteries.md) | Per-robot battery specs, where to source replacements, shipping notes |

## Who This Is For

- **AI developers** who need a robot to deploy on and don't know where to start
- **Robot operators** looking for spare parts, batteries, or alternative sourcing
- **Data collection startups** evaluating hardware for teleoperation rigs
- **Procurement teams** trying to buy Chinese hardware from outside China
- **Anyone** who's spent hours on Taobao with Google Translate

## Finding Information on Chinese Platforms

A significant amount of robotics hardware information — pricing, availability, unboxings, teardowns, and real-world usage — is only available in Chinese and only on Chinese platforms. If you rely exclusively on English-language sources, you will miss products, pay higher prices, and be months behind on what's actually shipping.

**Where to look:**

| Platform | What It's Best For | URL | Notes |
|---|---|---|---|
| **Taobao** (淘宝) | Product listings, domestic pricing, availability | [taobao.com](https://www.taobao.com) | Use image search for best results; app required for full features |
| **RedNote** (小红书) | Hands-on reviews, unboxings, real-world usage videos | [xiaohongshu.com](https://www.xiaohongshu.com) | Search in Chinese for product names; the algorithm surfaces relevant content fast |
| **JD.com** (京东) | Official pricing, authorized distributors, faster shipping | [jd.com](https://www.jd.com) | More curated than Taobao; better for confirming official list prices |
| **1688** (阿里巴巴) | Bulk pricing, manufacturer-direct sourcing | [1688.com](https://www.1688.com) | Primarily B2B; useful for understanding supply chain pricing |
| **Bilibili** (哔哩哔哩) | Technical deep-dives, teardowns, SDK walkthroughs | [bilibili.com](https://www.bilibili.com) | Search for robot model name + "SDK" or "拆机" (teardown) |
| **WeChat Groups** | Direct contact with manufacturers, community knowledge | — | Hard to find from outside; start with RedNote to discover group invites |

**Practical tips:**

- **Search in Chinese.** A product name in English often returns nothing. Translate the name or use the manufacturer's Chinese brand name. For example, Unitree = 宇树, Deep Robotics = 深度机器人.
- **Use image search.** If you don't know the Chinese name, upload a photo of the product on Taobao or RedNote — it works surprisingly well.
- **Prices on Taobao are negotiable.** Listed prices on Taobao are often higher than what you'll pay after messaging the seller, especially for bulk orders.
- **Domestic vs. export pricing.** Many products have different prices for domestic Chinese buyers vs. international buyers ("Laowai price"). The lists in this repo publish both where known. If you can source through a Chinese partner, you'll often pay less.
- **You'll need the app.** Full Taobao and RedNote functionality (messaging sellers, placing orders) requires their mobile apps. The web versions are limited.

## Relationship to Co-Embodiment

This repo is a companion to the [Co-Embodiment Working Group](https://github.com/intercognitive/co-embodiment). That repo defines the standards for how robots declare themselves, advertise capabilities, and share embodiment across multiple agents. This repo answers the practical question: *which robots are actually available, and how do I get started with them?*

If you're building adapters, abstractions, or session managers that sit on top of these SDKs, the [co-embodiment proposals](https://github.com/intercognitive/co-embodiment/tree/main/proposals) are where you should contribute.

## Contributing

See [CONTRIBUTING.md](CONTRIBUTING.md). The bar is low: know about a robot, SDK, sensor, actuator, or battery that isn't listed? Open a PR and add a row to the table. 

## Share This

If these lists helped you, share them:
- Post on Twitter/X and tag [@Intercognitive](https://twitter.com/intercognitive)
- Drop the link in robotics Discords, Slacks, and group chats
- Send a PR — the best thanks is adding something you know about that's missing

---

*Maintained by the Intercognitive Foundation. Not exhaustive. Not vendor-endorsed. Always verify specs and prices before purchasing.*
