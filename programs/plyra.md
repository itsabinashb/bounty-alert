# Plyra

- Page: https://immunefi.com/bug-bounty/plyra/scope/
- Max bounty: $1,000
- KYC required: yes
- Paused: no
- Invite only: no
- Program type: Smart Contract
- PoC required for: smart_contract - critical
- End date: (none)

## Assets in scope (6)

- [smart_contract] https://github.com/PlyraCode/plyra-protocol/blob/40d69402835026df50ef90aa95c92cd2aed10d41/src/forge/ForgeFactoryV2.sol — ForgeFactoryV2 and ForgeVaultV2Deployer (not deployed - source at commit)
- [smart_contract] https://github.com/PlyraCode/plyra-protocol/blob/40d69402835026df50ef90aa95c92cd2aed10d41/src/forge/ForgeVaultV2.sol — ForgeVaultV2 (not deployed - source at commit)
- [smart_contract] https://github.com/PlyraCode/plyra-protocol/blob/40d69402835026df50ef90aa95c92cd2aed10d41/src/forge/interfaces/IPortfolioSealLike.sol — IPortfolioSealLike (not deployed - source at commit)
- [smart_contract] https://github.com/PlyraCode/plyra-protocol/blob/40d69402835026df50ef90aa95c92cd2aed10d41/src/libraries/MeridianMath.sol — MeridianMath (not deployed - source at commit)
- [smart_contract] https://github.com/PlyraCode/plyra-protocol/blob/40d69402835026df50ef90aa95c92cd2aed10d41/src/libraries/WaterfallDistributor.sol — WaterfallDistributor (not deployed - source at commit)
- [smart_contract] https://snowtrace.io/address/0x156102CBe1DEA177cF2c5C68CaE5B7837d5C46f3 — PortfolioSeal

## Asset notes

**Vault contracts.** ForgeVaultV2, its factory and the loss waterfall are not deployed yet. Their source at commit 40d69402835026df50ef90aa95c92cd2aed10d41 of https://github.com/PlyraCode/plyra-protocol is in scope: src/forge/ForgeVaultV2.sol, src/forge/ForgeFactoryV2.sol (with ForgeVaultV2Deployer), src/libraries/WaterfallDistributor.sol, src/libraries/MeridianMath.sol and src/forge/interfaces/IPortfolioSealLike.sol. ForgeVaultV2 has no owner or admin. Plyra will deploy the vault contracts from this commit without further changes. If Plyra adds or changes a vault contract, its commit is added to this page before the contract holds any funds. Reports on them are judged on that source, deployed locally as described under Proof of concept. When the vault contracts are deployed, this page is updated to list the deployed addresses. Until that update is published, the source at the listed commit stays in scope and the deployed contracts are not. From the date of the update, the deployed contracts are in scope instead of the commit. Each report is judged under the program as it was when the report was submitted.

Anything not listed under Assets in Scope is out of scope.

## Impacts in scope (8)

- [smart_contract] Critical: A loan or receipt proof accepted by PortfolioSeal for a record that was not in the sealed book or receipts.
- [smart_contract] Critical: Changing or deleting a seal already recorded, by anyone, including the owner and the tenant's own publisher key: anything sealAt() returns for an existing tenant, day and sequence number, or an institution confirmation once it is recorded. Publishing a correction as a new seal at the next sequence number is expected behaviour and is not a change to a recorded seal, and neither is the institution's first confirmation of a seal.
- [smart_contract] Critical: Direct theft of any user funds, whether at-rest or in-motion, including yield credited to a holder and not yet claimed.
- [smart_contract] Critical: Permanent freezing of funds.
- [smart_contract] Critical: Protocol insolvency: a bug in the vault contracts leaves a pool's token balance below the cash it holds for others: idle cash, yield reserved for holders, accrued fees and residual amounts held (in ForgeVaultV2: idleCash + yieldReserved + feesAccrued + residualHeld), or the tranche NAVs no longer add up to idleCash + deployed. Capital lent to the originator, and a default the loss waterfall writes down as designed, are not insolvency.
- [smart_contract] Critical: Publishing a seal for a tenant without that tenant's registered publisher key.
- [smart_contract] Critical: Recording an institution confirmation without the institution's key, or on a seal other than the one the institution named.
- [smart_contract] Critical: Registering a tenant or changing a tenant's keys without the owner multisig.

## Impact notes

__Definitions__

- A seal is what PortfolioSeal records for one tenant and one day: the roots, digests and counts that the publisher sends, with a sequence number. A correction for the same day is a new seal with the next sequence number.
- The sealed book and the receipts of a seal are the records whose Merkle roots that seal holds.
- Yield credited to a holder and not yet claimed is the yield ForgeVaultV2 records as claimable by that holder (claimableYield). It counts as funds for both theft and permanent freezing. Coupons owed but not paid (couponArrears) are not funds the vault holds. Tokens sent to a contract with a plain transfer, outside the contract's own functions, are not funds for any impact.
- Value that a bug moves from one holder or tranche to another, against the terms in src/forge/TRUST.md, counts as theft when the person who triggers the bug can withdraw or claim that value.
- Impacts on PortfolioSeal are assessed on the contract deployed at the listed address. Impacts on the vault contracts are assessed on the source at the listed commit: the five files listed in Assets in Scope. Other files in the repository, including the deploy script, are not part of this asset; PortfolioSeal is assessed only on the deployed contract.
- Permanent means it can't be undone by any means, including by redeploying the vault contracts or by an action of a trusted role. For the vault source, this is judged on a deployment of the listed commit: that the code could still be fixed before it is deployed does not make a freeze temporary.
- A difference caused only by rounding, of at most one smallest unit of the token per operation, is not theft, freezing or insolvency on its own. It is an impact when the report shows that repeating it takes, locks or leaves the pool short of more value than the repeated attack costs in gas, at Avalanche C-Chain prices on the day the report is submitted.

__Proof of concept__

1. Every report needs a runnable proof of concept. Reports without one are closed.
2. PortfolioSeal: run the proof of concept on a local fork of Avalanche C-Chain mainnet, against the contract deployed at the listed address. Never on mainnet or a public testnet.
3. Vault contracts: deploy the source at the listed commit on a local anvil chain with the repository's deploy script, script/DeployLocal.s.sol, which uses the production settings (a 6-decimal USD stablecoin, a protocol fee of 0, a minimum loss timelock of one day, and the guardian and treasury set to the owner multisig), and run the proof of concept against it. The script only sets that starting configuration: a bug that exists only in the deploy script, and not in the vault source, is out of scope. Plyra deploys with these settings, so a bug that needs other factory settings, for example a protocol fee above 0, is not eligible. A Foundry test that runs this script is accepted too.
4. On the fork or local chain, the proof of concept may act as the PortfolioSeal owner, a publisher or an institution, and as the vault factory owner, a pool's originator or guardian, to do what those roles do in normal use, for example registering a test tenant, setting test keys, publishing a seal, creating a pool, drawing or repaying capital, or reporting a real loss. Normal use means an action the role is meant to take, with honest values, as described on this page and in src/forge/TRUST.md. The attacker must not hold any of these roles, and the attack must not need a role to act maliciously or to be compromised, except in the cases that Out of scope says are in scope, for example an originator using a bug to do more than its role allows. For verification bugs, the proof of concept must show that the contract accepts what it should reject.
5. The proof of concept must call the real in-scope code. Tests that replace in-scope components with mocks or stubs, and calculations that never call project code, do not prove an impact. It must be runnable code with exact commands.

__Known issues and audits__

An issue is known if Plyra knew about it before the report was submitted and can show it, including when a fix exists but is not deployed yet: issues in the Known Issues list, findings in the listed audits (fixed or not), published advisories that Plyra had recorded as affecting this code, and dated records Plyra shared privately with Immunefi. Known issues are not eligible for a reward.

A report that shows the exploit still works against a fix that is already deployed at the listed address, or, for the vault contracts, against a fix included in the source at the listed commit, is not a known issue.

Known issues:
- ForgeVaultV2: idle cash is included in the loss waterfall (Hexens PLYRA1-3, informational, acknowledged, not fixed). Link: https://hexens.io/audit-reports/plyra-protocol-nov-2026. Date: 2 Dec 2026.
- ForgeVaultV2: deposit() settles yield when it does not need to (Hexens PLYRA1-10, informational, acknowledged, not fixed). Link: https://hexens.io/audit-reports/plyra-protocol-nov-2026. Date: 2 Dec 2026.

Audits:
- Hexens, Security Review Report for Plyra Protocol, final report 2 December 2026: https://hexens.io/audit-reports/plyra-protocol-nov-2026.

## Rewards

- [smart_contract] Critical: fixedReward=$1,000, rewardCalculationPercentage=0, rewardModel=fixed

## Reward notes

Every valid Critical report is paid USD 1,000. The reward is a fixed amount and not a share of the funds at risk, for every asset in scope, including the vault contracts after they are deployed, until this section is changed. The reward is fixed: repeating an attack does not change it. Reports that share a root cause and one fix are paid once, as one report, even when the bug reaches several impacts or appears in several contracts. Where each contract needs its own fix, each fix is a separate report. A bug in a shared library, such as MeridianMath, is one report, however many contracts use it. Where the generic reward calculation shown on this page differs, this section applies. This program follows Primacy of Rules: only the impacts listed under Impacts in Scope are eligible for a reward.

Rewards are paid in USDC on Avalanche C-Chain.

## Out of scope (program-specific)

__Out of scope__

These rules add to Immunefi's default out-of-scope list. Where a rule below differs from a default item, the rule below applies to this program.

- Anything not listed under Assets in Scope.
- The Plyra website and web app.
- The off-chain service that builds, signs and publishes the seals, and the proof files it produces. A bug in PortfolioSeal is in scope even when its impact completes off-chain.
- Attacks that need a trusted role to act maliciously or to be compromised: the PortfolioSeal owner (the Safe multisig 0xa34814f8047fefed664dd1ebb4e95b643a79e058 and its signers); each tenant's publisher key and institution key, acting on that tenant's own seals, and the publisher on the performance reports of that tenant's pools, while it is the registered key; the owner of the vault factory (Plyra's Safe multisig) and its signers; and each pool's originator and guardian, acting on their own pool within what src/forge/TRUST.md says the role can do. A bug that lets a pool's originator or guardian do more than that, and so reach a listed impact, is in scope. A bug that lets anyone else act as one of these roles, including another tenant's keys, another pool's originator or guardian, or a key the owner has replaced, is in scope. Changing or deleting a recorded seal, or a recorded institution confirmation, is in scope even when the owner, the tenant's own publisher key or its institution key does it.
- Code that is not deployed at the listed address, other than the vault source at the listed commit: other branches and commits, tests, mocks and deployment scripts.
- Known issues, as defined under Known issues and audits.

__Expected behaviour__

The behaviour below is expected and is not a vulnerability on its own. A report that shows one of these mechanisms reaching a listed impact remains in scope, unless it is a known issue.

- A seal is never overwritten: a correction for a day is a new seal with the next sequence number, and seal(), verifyLoan() and verifyReceipt() read the day's latest seal.
- A proof made before a correction that changes its Merkle root verifies only through verifyLoanAt() or verifyReceiptAt() with its sequence number.
- Publishing exactly what the day's latest seal already holds reverts, so a retried job does nothing.
- The owner can register a tenant and replace its publisher and institution keys at any time, but can never change or remove a seal.
- Ownership cannot be renounced.
- Sending a proof on-chain makes that loan's salt and record hash public; a seal alone reveals nothing about any loan.
- An institution confirmation covers one seal; a correction published after it needs its own confirmation.
- A publisher can seal any calendar date from 2000 to 2999; the contract does not compare the day with the current date.
- Vault contracts: the behaviour documented in src/forge/TRUST.md at the listed commit is expected, including the freeze on withdrawals while a reported loss waits out its timelock, and the order of withdrawals in a default. An outcome that TRUST.md itself describes is not a listed impact, even when a holder ends up with less because of it. A loss that TRUST.md does not describe is in scope when it reaches a listed impact.

## Out of scope and rules

(none)

## Prohibited activities (program-specific)

(none)

## Known issues (4)

- ForgeVaultV2: a tranche's last share could leave while the tranche carried part of a gathered loss, so a later veto or recovery landed on a tranche with no shares and that cash was stuck. Reported through this program December 21, 2026; fixed at commit 40d6940. (https://github.com/PlyraCode/plyra-protocol/blob/40d69402835026df50ef90aa95c92cd2aed10d41/README.md#known-issues)
- ForgeVaultV2: deposit() settles yield when it does not need to (Hexens PLYRA1-10, informational, acknowledged, not fixed) (https://hexens.io/audit-reports/plyra-protocol-nov-2026)
- ForgeVaultV2: idle cash is included in the loss waterfall (Hexens PLYRA1-3, informational, acknowledged, not fixed) (https://hexens.io/audit-reports/plyra-protocol-nov-2026)
- ForgeVaultV2: in an Active pool with a tranche short of its allocation of the capital out, the tranches together could release more than the idle cash, so one holder's exit could take another holder's exit window. Reported through this program December 21, 2026; fixed at commit 40d6940. (https://github.com/PlyraCode/plyra-protocol/blob/40d69402835026df50ef90aa95c92cd2aed10d41/README.md#known-issues)
