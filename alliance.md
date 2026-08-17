---
okf_version: "0.2"
type: GameTopic
title: "Alliance"
description: ""
tags: [warera, wiki, politics, governance]
generated:
  by: process:extract_wiki.mjs
  at: "2026-07-19T15:41:56.319Z"
sources:
  - id: warera-wiki-upstream
    resource: "https://warera.wiki/en/alliance"
status: stable
stale_after: "2027-01-01"
---

# Alliance

An **Alliance** is a multi-country entity that allows countries to cooperate through shared membership, governance, communication, and military support. Each alliance has its own members, leader, laws, development, chat, and rankings

A country may only be a member of **one alliance** at a time

## Creating an Alliance

A country creates an alliance by passing the **Create Alliance** law.

Creating an alliance requires:

- An alliance name between **3 and 40 characters**
- An alliance color.

The founding country becomes the alliance's first member, and its President automatically becomes the alliance leader

## Joining and Leaving

Countries join alliances through alliance laws

The alliance first passes an **Invite Country** law, which triggers an **Accept Invite** law in the target country. Once accepted, the country becomes a member of the alliance

Countries may leave an alliance by passing the **Leave Alliance** law, while alliances may remove members through the **Kick Country** law

### Cooldowns

- After leaving an alliance, a country cannot rejoin **the same alliance** for **14 days**.
- After leaving or being kicked from an alliance, a country cannot create or join **any alliance** for **7 days**.

## Alliance Laws

Alliances can vote on the following laws:

- Invite Country
- Kick Country
- Nominate Leader
- Rename Alliance
- Change Color
- Dissolve Alliance

Alliance laws last **24 hours** and require **more than 50% approval** from the Presidents of member countries to pass

Alliance laws currently have **no enactment cost**

## Alliance Leader

The alliance leader is initially the President of the founding country

Leadership may later be transferred through the **Nominate Leader** alliance law

## Alliance Chat

Every alliance has its own private chat

Access is automatically granted to:

- The alliance leader
- Presidents/Vice of member countries

## Alliance Battle Bonus

Alliance members receive a damage bonus when supporting fellow alliance members in battle

The bonus is determined by the alliance's share of the world's total development

- Up to **15%** of world development: **+10%** damage bonus.
- Above **15%**, the bonus decreases by **0.5%** for every additional **1%** of world development.
- The bonus cannot drop below **0%**.

Examples:

| Alliance Share | Damage Bonus |
| --- | --- |
| 15% | +10% |
| 20% | +7.5% |
| 30% | +2.5% |
| 35%+ | 0% |

## Alliance Maintenance

Each alliance member pays a daily **Paper** upkeep from its country's inventory

The upkeep is calculated using the country's **average development** plus **50%** of the alliance's total average development

Countries that cannot pay the upkeep become **Suspended**

Suspended members:

- Lose the alliance battle damage bonus.
- Automatically regain their bonus once they are able to pay the upkeep during the maintenance cycle

## Disbanded Alliances

When the last member leaves an alliance, it becomes **Disbanded**

Disbanded alliances:

- Keep their name.
- Record the date they were disbanded.
- Are removed from rankings and the map.
- Cannot be rejoined or restored.

## Alliance Rankings

Every alliance appears on the Alliance Rankings page, where alliances can be compared by statistics including:

- Development
- Weekly Damage
- Total Damage
- Population
- Other alliance statistics

## Region Upgrade Bonuses

When defending an allied country, region upgrade bonuses are reduced.

The **Military Base** attack bonus and **Bunker** defense bonus apply:

- A **full bonus** for all citizens of the country that owns the region
- A **halved bonus** for allied countries fighting/defending

## Development

Alliance maintenance and other cost calculations use **Average Development**.

Development is divided into three values:

- **Core Development**
- **Current Development**
- **Average Development**

Average Development is calculated as the midpoint between **Core Development** and **Current Development**.

Most mechanics that previously used Core Development now use Average Development instead, including:

- Alliance maintenance
- Diplomacy maintenance
- Battle order costs
- Region upgrade maintenance
