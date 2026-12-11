---
layout: default
title: Security incident response plan
permalink: /incident-response/
description: What Sentire Labs does if a security incident or vulnerability affects PulseDB.
---

# Security incident response plan

<p class="lede">What Sentire Labs does if something goes wrong with PulseDB's security.</p>

<p class="meta">Last updated: December 11, 2026 · Owner: Baladan Cho, Sentire Labs LLC</p>

## Who is responsible

Sentire Labs is a one-person company. The founder, Baladan Cho, is the incident lead for every step below and is reachable at **support@sentire-labs.com**. Security reports arrive at that address, through Atlassian, or through the Marketplace security bug bounty program if PulseDB later joins it.

## What counts as an incident

- Any sign that customer data could be seen by someone who should not see it.
- A vulnerability in PulseDB or one of its libraries that could be exploited.
- Unauthorized access to a Sentire Labs account that can change PulseDB, such as GitHub, the Atlassian developer account, or the Marketplace partner account.

## Steps

| Step | What happens | Time limit |
|---|---|---|
| 1. Acknowledge | Confirm receipt to whoever reported it. | Within 2 business days, as promised on the [Data and security](../security/) page |
| 2. Investigate | Find the cause, how long it was present, whether any data could have been exposed, and which customers are affected. | Start immediately |
| 3. Notify Atlassian | Raise a P1 ticket in Atlassian's ecosystem service desk with what is known so far. | Within 24 hours of confirming an incident |
| 4. Contain | Stop the harm: disable the affected feature, roll back to a safe version, rotate any exposed credentials, or ask Atlassian to delist PulseDB temporarily. | As fast as possible; update Atlassian at least every 6 hours until contained |
| 5. Fix | Ship a corrected version and confirm the fix works. Vulnerabilities are fixed within the timelines in Atlassian's Marketplace security bug fix policy. | Per Atlassian's policy |
| 6. Notify customers | Tell affected customers what happened, what data was involved, and what they should do, using Atlassian's incident or vulnerability notification template. | Ideally within 72 hours of identifying the incident |
| 7. Review | Check that nothing is left over, write down what was learned, improve this plan, and send the findings to Atlassian on the original ticket. | Within 2 weeks of the fix |

## How PulseDB's design limits the damage

- PulseDB runs only on Atlassian Forge and makes no outside connections, so data cannot be sent to an outside server.
- PulseDB stores no customer data. Charts are built in memory and discarded.
- Data is always read as the person viewing the page, so PulseDB can never show someone data they could not already see.
- All Sentire Labs accounts that can change PulseDB use two-step login.

## Legal duties

Sentire Labs will also meet any legal or contractual notice duties, such as notifying data protection authorities where the law requires it.
