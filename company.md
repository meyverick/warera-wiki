---
title: "Company"
description: "Companies allow players to produce items"
path: "company"
source_url: "https://warera.wiki/en/company"
created_at: "2025-07-14T16:58:33.932Z"
updated_at: "2026-03-15T17:24:58.661Z"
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

<table><tbody><tr><td><strong>Level</strong></td><td>1</td><td>2</td><td>3</td><td>4</td><td>5</td><td>6</td><td>7</td></tr><tr><td><strong>Steel required</strong></td><td>0</td><td>20</td><td>40</td><td>80</td><td>160</td><td>320</td><td>640</td></tr><tr><td><strong>PP/h</strong></td><td>1</td><td>2</td><td>3</td><td>4</td><td>5</td><td>6</td><td>7</td></tr></tbody></table>

###### Storage

The Storage of a Company controls how many Production Points (PP) can be stored inside the company before it's full. When Storage is full, a company is unable to produce any more PPs, until the owner hits “Produce” and consumes the stored PPs to produce items. It has 7 levels, for a maximum of 1400 PPs stored.

<table><tbody><tr><td><strong>Level</strong></td><td>1</td><td>2</td><td>3</td><td>4</td><td>5</td><td>6</td><td>7</td></tr><tr><td><strong>Steel required</strong></td><td>0</td><td>10</td><td>20</td><td>40</td><td>80</td><td>160</td><td>320</td></tr><tr><td><strong>PP stored</strong></td><td>200</td><td>400</td><td>600</td><td>800</td><td>1000</td><td>1200</td><td>1400</td></tr></tbody></table>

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

<table><tbody><tr><td><strong>Target item&nbsp;</strong><br><strong>(1x)</strong></td><td>Grain</td><td>Limestone</td><td>Lead</td><td>Petroleum</td><td>Mysterious&nbsp;<br>Plant</td><td>Iron</td><td>Livestock</td><td>Fish</td><td>Steel</td><td>Concrete</td><td>Oil</td><td>Bread</td><td>Steak</td><td>Cooked&nbsp;<br>Fish</td><td>Light&nbsp;<br>Ammo</td><td>Ammo</td><td>Heavy&nbsp;<br>Ammo</td><td>Pill</td></tr><tr><td><strong>Consumed&nbsp;</strong><br><strong>PP</strong></td><td>1</td><td>1</td><td>1</td><td>1</td><td>1</td><td>1</td><td>20</td><td>40</td><td>10</td><td>10</td><td>1</td><td>10</td><td>20</td><td>40</td><td>1</td><td>4</td><td>16</td><td>200</td></tr><tr><td><strong>Consumed&nbsp;</strong><br><strong>item</strong></td><td>-</td><td>-</td><td>-</td><td>-</td><td>-</td><td>-</td><td>-</td><td>-</td><td>10 Iron</td><td>10 Limestone</td><td>1 Petroleum</td><td>10 Grain</td><td>1 Livestock</td><td>1 Fish</td><td>1 Lead</td><td>4 Lead</td><td>16 Lead</td><td>200 Mysterious Plant</td></tr><tr><td><strong>Total PPs to&nbsp;</strong><br><strong>fully produce</strong></td><td>1</td><td>1</td><td>1</td><td>1</td><td>1</td><td>1</td><td>20</td><td>40</td><td>20</td><td>20</td><td>2</td><td>20</td><td>40</td><td>80&nbsp;</td><td>2</td><td>8</td><td>32</td><td>400</td></tr></tbody></table>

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
