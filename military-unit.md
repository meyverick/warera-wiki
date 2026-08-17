---
okf_version: "0.2"
type: GameTopic
title: "Military Unit"
description: "Military Units allow players to boost damage as a group"
tags: [warera, wiki, military, combat]
generated:
  by: process:extract_wiki.mjs
  at: "2026-07-24T17:09:21.372Z"
sources:
  - id: warera-wiki-upstream
    resource: "https://warera.wiki/en/military-unit"
status: stable
stale_after: "2027-01-01"
---

# Military Unit

Military Units are a game mechanic that allows players to boost damage and provide a small amount of health regeneration as a group.

## Creating a Military Unit

Any player can create a Military Unit, as long as they can afford its creation cost of 300x [Concrete](./items/concrete.md).

Any player can create up to 3 Military Units, but can only be a member of a single Military Unit at any point in time.

A Military Unit's location can be set to any region in the world upon creation, but the location selected has a purely symbolic effect.

## Chat

Military Units have a dedicated in-game chat group that only members can read and write messages to.

## Helping members

Military Unit members can ask for help; 5 other members can then help as an action. Each help will immediately regenerate 2 health points for the requester (for a total regeneration of 10 health points). Each member can request help once every 12 hours.

Both asking for help and helping other members has no costs involved.

If players plan on using [Pill](./items/pill.md)s to buff their damage, it's wise to time the help request during the buff period, to maximize the buffed damage potential.

## Battle orders

The Military Unit's owner and commanders can create battle orders for any side in any [Battle](./battle.md)

The priority of a battle order determines both its damage bonus and its base Paper cost, the Paper cost scales with the number of members in the Military Unit

The cost is calculated using the following formula:

> **Paper Cost = Base Cost × max(1, floor(members / 5))**

### Battle Order Priorities

| Order Priority | Base Paper Cost | Damage Bonus |
| --- | --- | --- |
| Low | 5 | +5% |
| Medium | 10 | +10% |
| High | 20 | +15% |

For example, a Military Unit with **21 members** has the formula of `⌊21 / 5⌋ = 4` doing a **High** priority battle order costs **20 × 4 = 80 Paper**

## Upgrades

Military units have headquarters, which provide a damage bonus % once upgraded, and dormitories, which allow having more members.

### Headquarters

Headquarters provide a damage bonus % to its members, while it's active. The headquarters can be activated or deactivated at any time, but it has an activation period of 3 – 4 hours (3 hours + time until the next hourly regen tick).

The headquarters consume [Oil](./items/oil.md) while it's active, and it's automatically deactivated once the [Oil](./items/oil.md) in the Military Unit's inventory runs out.

| Level | 1 | 2 | 3 | 4 |
| --- | --- | --- | --- | --- |
| [Steel](./items/steel.md) required | 100 | 200 | 300 | 600 |
| Damage bonus % | +5% | +10% | +15% | +20% |
| Hourly [Oil](./items/oil.md) maintenance cost | 1 | 2 | 5 | 10 |

### Dormitories

Dormitories allows the Military Unit to have more members.

The more members there are in the Military Unit:

- It becomes more likely that there will be someone available to fulfill help requests
- Headquarters become more effective, since it'll provide its bonus to more members of the Military Unit at the same cost
- There will be more players to share the overall cost of Headquarters maintenance and battle orders

| Level | 1 | 2 | 3 | 4 | 5 |
| --- | --- | --- | --- | --- | --- |
| [Steel](./items/steel.md) required | – | 200 | 300 | 400 | 500 |
| Maximum number of members | 5 | 10 | 15 | 20 | 25 |

## Applications

The Military Unit's owner and commanders can create recruitment offers, that any player can then apply for.

The recruitment offers have a description, an entry fee that applicants have to pay once their application is accepted, and a minimum level that the applicants need to have in order to apply.

A player can only be a member of a single Military Unit at any time, and thus, applications can only be accepted if the player is not a member of another Military Unit at the time.

The Military Unit's owner and commanders can accept or reject an application at their discretion.

## Account

Similar to a [Country](./country.md), a Military Unit has its own account, and associated inventory. The Military Unit's owner and commanders can trade items in the [Trading Market](./trading-market.md), on the Military Unit's behalf.

A Military Unit's account can be increased by:

- Having its members donate coins
- Collecting entry fees from applications
- Selling items for profit in the [Trading Market](./trading-market.md)

The accumulated funds can then be used for creating battle orders, or for purchasing [Oil](./items/oil.md), which gets consumed by active headquarters.
