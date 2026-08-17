---
okf_version: "0.2"
type: GameTopic
title: "Company"
description: "Companies allow players to produce items"
tags: [warera, wiki, economy, market]
generated:
  by: process:extract_wiki.mjs
  at: "2026-03-15T17:24:58.661Z"
sources:
  - id: warera-wiki-upstream
    resource: "https://warera.wiki/en/company"
status: stable
stale_after: "2027-01-01"
---

# Company

![](/screenshots/company.png)

A Company that produces Heavy Ammo

Companies are a game mechanic that allows players to produce items and hire other players.

## Obtaining

All players will get one free Grain production company when they join. Additional companies can be created by investing 100x [Concrete](/items/concrete).

## Components and Upgrades

A company has 2 components that can be upgraded:

- Automated Engine
- Storage

The components can be upgraded by investing [Steel](/items/steel) in them. A company's value goes up when its components are upgraded.

###### Automated Engine

The Automated Engine of a Company produces a number of Production Points (PP) per hour by itself, without consuming any player stats or currency. It has 7 levels, for a maximum of 7 PP/h.

| Property | Details |
| --- | --- |
| **Level** | 1 | 2 | 3 | 4 | 5 | 6 | 7 |
| **Steel required** | 0 | 20 | 40 | 80 | 160 | 320 | 640 |
| **PP/h** | 1 | 2 | 3 | 4 | 5 | 6 | 7 |

###### Storage

The Storage of a Company controls how many Production Points (PP) can be stored inside the company before it's full. When Storage is full, a company is unable to produce any more PPs, until the owner hits “Produce” and consumes the stored PPs to produce items. It has 7 levels, for a maximum of 1400 PPs stored.

| Property | Details |
| --- | --- |
| **Level** | 1 | 2 | 3 | 4 | 5 | 6 | 7 |
| **Steel required** | 0 | 10 | 20 | 40 | 80 | 160 | 320 |
| **PP stored** | 200 | 400 | 600 | 800 | 1000 | 1200 | 1400 |

###### Production and Recipes

The owner of the company can self-work at the company to produce PP, which are stored in the Storage. Self-working consumes the owner's Entrepreneurship stat.

In order for other players to work for a company, the owner must create a job offer, specifying a wage value in Coins/PP, which then appears in the Job market. Other players can join a company by accepting a job offer.

As an employee of the company, a player can consume their Energy stat to work. A work session consumes 10 Energy and will produce an amount of PP for the company. The amount of PP will be tied to the employee's Production skill. With no skill points invested in Production, each worker will produce 12 PP per session, or a total of 12 PP per 10 Energy.

An owner will automatically pay an employee each time they work :

1.  The total wage is calculated: PP produced x Wage/PP
2.  The total wage is debited from the owner's account, if that wouldn't set their account below 0 (if that would happen, the work session fails)
3.  The income tax (percentage of total wage) of the country that the company is located in is sent to that country's treasury. If that region is a core region of another country, a portion of the income tax will get hijacked by the occupied country (0.5% of tax per resistance value of the region)
4.  The employee's account is credited with the final wage (total wage minus income tax)

###### Recipes

The owner can hit “Produce” on the company's menu to consume all possible components of the production recipe, in order to produce items.

Raw Materials are produced from PPs alone, while Processed Materials are produced from PPs and raw materials.

| Property | Details |
| --- | --- |
| **Target item**   
**(1x)** | Grain | Limestone | Lead | Petroleum | Mysterious   
Plant | Iron | Livestock | Fish | Steel | Concrete | Oil | Bread | Steak | Cooked   
Fish | Light   
Ammo | Ammo | Heavy   
Ammo | Pill |
| **Consumed**   
**PP** | 1 | 1 | 1 | 1 | 1 | 1 | 20 | 40 | 10 | 10 | 1 | 10 | 20 | 40 | 1 | 4 | 16 | 200 |
| **Consumed**   
**item** | \- | \- | \- | \- | \- | \- | \- | \- | 10 Iron | 10 Limestone | 1 Petroleum | 10 Grain | 1 Livestock | 1 Fish | 1 Lead | 4 Lead | 16 Lead | 200 Mysterious Plant |
| **Total PPs to**   
**fully produce** | 1 | 1 | 1 | 1 | 1 | 1 | 20 | 40 | 20 | 20 | 2 | 20 | 40 | 80  | 2 | 8 | 32 | 400 |

## Production Bonus (Country, Deposit)

Production bonus is a boost to the amount of PP that a company produces, expressed in percentages (%). It varies, depending on the location of the company.

Production bonus applies to PP produced by employees (workers), self-working and the Automated Engine.

[Countries](/country) will offer production bonus to companies located within them, depending on the amount of Strategic Resources found in that country's owned regions.

Some regions also contain Resource Deposits – if a company is located in a region which has an active Resource Deposit of the Raw Material that it produces, it will get a 30% production bonus.

These two sources of production bonus are added together for a final percentage value.

## Editing a company

A company can be renamed for free at any time. The name does not have to be unique.

A company can be moved to another location at any time, for the cost of 5x Concrete. This can be useful in order to maximize the production bonus.

## Downgrading and Destruction

All upgrades can be reversed, but only 80% of the invested materials will be returned to the player.

A company can be destroyed, but only 80% of the invested materials will be returned to the player.
