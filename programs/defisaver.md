# DeFi Saver

- Page: https://immunefi.com/bug-bounty/defisaver/scope/
- Max bounty: $350,000
- KYC required: no
- Paused: no
- Invite only: no
- Program type: Smart Contract
- PoC required for: smart_contract - critical, smart_contract - high
- End date: (none)

## Assets in scope (1)

- [smart_contract] https://github.com/defisaver/defisaver-v3-contracts/tree/main/contracts — Defi Saver V3 (excluding the 'mocks' and 'views' folders)

## Asset notes

However, only those in the Assets in Scope table are considered as in-scope of the bug bounty program.

## Impacts in scope (6)

- [smart_contract] Critical: Direct theft of any user funds, whether at-rest or in-motion, other than unclaimed yield
- [smart_contract] Critical: Permanent freezing of funds
- [smart_contract] High: Permanent freezing of unclaimed yield
- [smart_contract] High: Temporary freezing of funds
- [smart_contract] High: Theft of unclaimed yield
- [smart_contract] Medium: Griefing, excluding gas griefing (e.g. no profit motive for an attacker, but damage to the users or the protocol)

## Impact notes

(none)

## Rewards

- [smart_contract] Critical: maxReward=$350,000, rewardCalculationPercentage=10, rewardModel=up_to
- [smart_contract] High: maxReward=$30,000, minReward=$10,000, rewardModel=range
- [smart_contract] Medium: maxReward=$10,000, minReward=$2,000, rewardModel=range

## Reward notes

Rewards are distributed according to the impact of the vulnerability based on the [Immunefi Vulnerability Severity Classification System V2.2](https://immunefi.com/immunefi-vulnerability-severity-classification-system-v2-2). This is a simplified 5-level scale, with separate scales for websites/apps and smart contracts/blockchains, encompassing everything from consequence of exploitation to privilege required to likelihood of a successful exploit.

All High and Critical Smart Contract bug reports require a PoC to be eligible for a reward. Explanations and statements are not accepted as PoC and code is required.

Critical smart contract vulnerabilities are capped at 10% of economic damage, primarily taking into consideration funds at risk, but also PR and branding aspects, at the discretion of the team. However, there is a minimum reward of __USD 50 000__.

All vulnerabilities marked in the [security reviews](https://github.com/DecenterApps/defisaver-v3-contracts/tree/main/audits) are not eligible for a reward.

Payouts are handled by the __Defi Saver__ team directly and are denominated in USD (USDC).

## Out of scope (program-specific)

- Attacks that requires a malicious bot
- Attacks that require users to click on external links (phishing)
- Lack of SSL/TLS best practices
- DDoS vulnerabilities
- Attacks requiring privileged access from within the organization
- Feature requests
- Best practice critiques
- Customer support pop-up (aka Helpcrunch integration)

## Out of scope and rules

(none)

## Prohibited activities (program-specific)

(none)

## Known issues (0)

(none)
