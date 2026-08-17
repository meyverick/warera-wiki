---
okf_version: "0.2"
type: GameTopic
title: "Mercenary Contract"
description: ""
tags: [warera, wiki, military, combat]
generated:
  by: process:extract_wiki.mjs
  at: "2026-08-09T06:06:47.804Z"
sources:
  - id: warera-wiki-upstream
    resource: "https://warera.wiki/en/mercenary-contract"
status: stable
stale_after: "2027-01-01"
---

# Mercenary Contracts

Mercenary Contracts allow countries to hire [Military Units](./military-unit.md) to fight during a battle.

The system uses a **reverse auction**, where Military Units compete by offering the **lowest price per 1,000 damage**  
Like if the current bid for a contract is 0.10 you can only bid lower which is 0.09.. Etc  
![](https://i.ibb.co/QLDY5H7/Screenshot-2026-08-04-233036.png)

~Note: if you took a contract, you cannot hit for a bounty

## Creating an Auction

Countries can create a mercenary auction only for **battles they are currently participating in**  
You cannot issue contract for other countries ![happi](https://i.postimg.cc/tChzSDfX/Buh.webp)

When creating an auction, the following settings must be configured:

- **Budget** - Maximum budget the country is willing to pay
- **Minimum Damage** - Damage the winning the military unit must deal to complete the contract
- **Duration** - Between **5 and 25 minutes**
- **Round** - Which round should be the contract for
- **Professionals Only** - Restricts bidding to Military Units with **5 or more Reputation**

![](https://i.postimg.cc/BnFfVW3w/Screenshot-2026-08-04-232146.png)

## Bidding

Only **Military Unit Commanders & Owner** can place bids

- Each new bid must undercut the current lowest bid by at least **0.01**.
- If a bid is placed during the last **30 seconds**, the auction timer is extended by **60 seconds**.
- If the minimum possible bid (**0.01 per 1,000 damage**) is reached, the auction immediately ends and that bidder wins.

Military Unit members who are part of the issuing country's government **cannot bid** on that country's auctions

## Winning the Auction

When the auction ends, the Military Unit with the lowest bid wins the contract

Before the contract begins, the winning Military Unit pays a **10% acceptance fee** from its treasury

This fee is refunded once the contract is successfully completed

## Completing the Contract

To complete the contract, the Military Unit must deal at least the required amount of damage for the contracted side

Attacking the **opposite side** reduces the contract's progress instead of increasing it ![happi](https://i.postimg.cc/tChzSDfX/Buh.webp)

Payment of the contract is made **only after the contract has been completed**

The reward is automatically distributed among participating Military Unit members based on their damage per 1k

## Cancelling Contracts

If the issuing country cancels the contract before completion, it must pay the Military Unit a **10% cancellation fee**

## Reputation

Military Unit Reputation is affected by contract results.

- Successful contracts increase Reputation based on the money earned which is 1k coins paid for 1 Reputation point
- Failed contracts reduce Reputation based on the contract value, 1M = 1 Reputation point

Military Unit Reputation naturally decays by **20% every week** toward **0**, whether it is positive or negative

## Auction History

Auctions are not deleted after ending

The auction list includes separate **Active** and **Terminated** filters, allowing players to review previous auctions

Military Unit Commanders also receive an **Auction Outbid** notification whenever another Military Unit submits a lower bid
