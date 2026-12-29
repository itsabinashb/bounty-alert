# Ava Labs Avalanche

- Page: https://immunefi.com/bug-bounty/avalanche/scope/
- Max bounty: $30,000
- KYC required: yes
- Paused: no
- Invite only: no
- Program type: Smart Contract, Blockchain/DLT
- PoC required for: blockchain_dlt - critical, blockchain_dlt - high, blockchain_dlt - medium, blockchain_dlt - low, smart_contract - critical, smart_contract - high, smart_contract - medium
- End date: (none)

## Assets in scope (28)

- [blockchain_dlt] https://github.com/ava-labs/avalanchego/tree/v1.15.4 — AvalancheGo, including vms/evm and graft/coreth (C-Chain) and graft/subnet-evm. Release v1.15.4
- [blockchain_dlt] https://github.com/ava-labs/libevm/tree/a335c2ecf4df9fbd8460ae09c615860a27504c40 — libevm. Commit a335c2ecf4df, the version AvalancheGo v1.15.4 uses
- [smart_contract] https://github.com/ava-labs/icm-services/tree/validator-manager-v2.1.0/contracts — ICM contracts: Validator Manager, Teleporter and ICTT. Release validator-manager-v2.1.0
- [smart_contract] https://snowtrace.io/address/0x02d980a0d7af3fb7cf7df8cb35d9edbcf355f665 — SHIB.e
- [smart_contract] https://snowtrace.io/address/0x152b9d0fdc40c096757f570a51e494bd4b943e50 — BTC.b
- [smart_contract] https://snowtrace.io/address/0x19860ccb0a68fd4213ab9d8266f7bbf05a8dde98 — BUSD.e
- [smart_contract] https://snowtrace.io/address/0x2147efff675e4a4ee1c2f918d181cdbd7a8e208f — ALPHA.e
- [smart_contract] https://snowtrace.io/address/0x249848beca43ac405b8102ec90dd5f22ca513c06 — CRV.e
- [smart_contract] https://snowtrace.io/address/0x37b608519f91f70f2eeb0e5ed9af4061722e4f76 — SUSHI.e
- [smart_contract] https://snowtrace.io/address/0x3bd2b1c7ed8d396dbb98ded3aebb41350a5b2339 — UMA.e
- [smart_contract] https://snowtrace.io/address/0x49d5c2bdffac6ce2bfdb6640f4f80f226bc10bab — WETH.e
- [smart_contract] https://snowtrace.io/address/0x50b7545627a5162f82a992c33b87adc75187b218 — WBTC.e
- [smart_contract] https://snowtrace.io/address/0x5947bb275c521040051d82396192181b413227a3 — LINK.e
- [smart_contract] https://snowtrace.io/address/0x596fa47043f99a4e0f122243b841e55375cde0d2 — ZRX.e
- [smart_contract] https://snowtrace.io/address/0x63a72806098bd3d9520cc43356dd78afe5d386d9 — AAVE.e
- [smart_contract] https://snowtrace.io/address/0x88128fd4b259552a9a1d457f435a6527aab72d42 — MKR.e
- [smart_contract] https://snowtrace.io/address/0x8a0cac13c7da965a312f08ea4229c37869e85cb9 — GRT.e
- [smart_contract] https://snowtrace.io/address/0x8ebaf22b6f053dffeaf46f4dd9efa95d89ba8580 — UNI.e
- [smart_contract] https://snowtrace.io/address/0x98443b96ea4b0858fdf3219cd13e98c7a4690588 — BAT.e
- [smart_contract] https://snowtrace.io/address/0x9eaac1b23d935365bd7b542fe22ceee2922f52dc — YFI.e
- [smart_contract] https://snowtrace.io/address/0xa7d7079b0fead91f3e65f86e8915cb59c1a4c664 — USDC.e
- [smart_contract] https://snowtrace.io/address/0xabc9547b534519ff73921b1fba6e672b5f58d083 — WOO.e
- [smart_contract] https://snowtrace.io/address/0xbec243c995409e6520d7c41e404da5deba4b209b — SNX.e
- [smart_contract] https://snowtrace.io/address/0xc3048e19e76cb9a3aa9d77d8c03c29fc906e2437 — COMP.e
- [smart_contract] https://snowtrace.io/address/0xc7198437980c041c805a1edcba50c1ce5db95118 — USDT.e
- [smart_contract] https://snowtrace.io/address/0xc7b5d72c836e718cda8888eaf03707faef675079 — SWAP.e
- [smart_contract] https://snowtrace.io/address/0xd501281565bf7789224523144fe5d98e8b28f267 — 1INCH.e
- [smart_contract] https://snowtrace.io/address/0xd586e7f844cea2f87f50152665bcbc2c279d8d70 — DAI.e

## Asset notes

In scope is the version listed for each asset.

- For AvalancheGo, that includes the C-Chain code in vms/evm and graft/coreth, and the Subnet-EVM code in graft/subnet-evm. Ava Labs updates the pinned release when a new AvalancheGo release activates on mainnet.
- Code that is only on master, in releases not listed here, in tests, mocks, examples or scripts is out of scope.
- ICM contracts are in scope only at the release tags listed.
- Smart contracts that third parties deploy on Avalanche are out of scope. Only the contracts listed here are covered.

## Impacts in scope (21)

- [blockchain_dlt] Critical: Ability to exfiltrate a node's staking keys (TLS or BLS) without direct machine access
- [blockchain_dlt] Critical: Direct loss of funds
- [blockchain_dlt] Critical: Network not being able to confirm new transactions (total network shutdown)
- [blockchain_dlt] Critical: Permanent freezing of funds (fix requires hardfork)
- [blockchain_dlt] Critical: Unintended permanent chain split requiring hard fork (network partition requiring hard fork)
- [blockchain_dlt] High: A peer without stake obtains resources reserved for validators (validator byte allocation, validator CPU allocation or validator priority in the message queues), or exceeds the aggregate caps on non-validator peers, by any means other than acquiring stake
- [blockchain_dlt] High: Causing network processing nodes to process transactions from the mempool beyond set parameters
- [blockchain_dlt] High: Influence over block production, timing or proposer selection of at least 5 times one's stake share
- [blockchain_dlt] High: Sustained degradation of consensus on a Primary Network validator that remains online, caused by unprivileged peers
- [blockchain_dlt] High: Unintended chain split (network partition)
- [blockchain_dlt] Medium: A bug in the respective layer 1 network code that results in unintended smart contract behavior with no concrete funds at direct risk
- [blockchain_dlt] Medium: Ability to display arbitrary logs to users
- [blockchain_dlt] Medium: Shutdown of a target or set of target nodes without brute force actions, but does not shut down the network
- [blockchain_dlt] Low: Modification of transaction fees outside of design parameters
- [smart_contract] Critical: Direct theft of any user funds, whether at-rest or in-motion, other than unclaimed yield
- [smart_contract] Critical: Permanent freezing of funds
- [smart_contract] Critical: Protocol insolvency
- [smart_contract] High: Temporary freezing of funds
- [smart_contract] Medium: Griefing (e.g. no profit motive for an attacker, but damage to the users or the protocol)
- [smart_contract] Medium: Theft of gas
- [smart_contract] Medium: Unbounded gas consumption

## Impact notes

Only the assets and impacts listed on this page are in scope.

## Definitions

- **Default node.** An AvalancheGo node built from the pinned in-scope release and run with mainnet defaults, plus only the reference overrides listed under "Test network for network-level impacts" below. Any other flag or setting makes it a non-default node.
- **Safeguards.** The protections enabled on a default node:
  - the inbound message throttler and its per-peer message buffer;
  - bandwidth and message-count limits;
  - per-peer CPU metering, which covers decompression and the message handler;
  - the CPU targeter;
  - the decoder memory and concurrency limits;
  - sybil protection;
  - the P-Chain limits described in EXP-4 in the Out of Scope section.
- **Sybil attack.** An attack whose impact does not occur with a single peer identity, whatever the number of identities the proof of concept uses. Exceeding the aggregate caps on non-validator peers is not a Sybil attack under this definition, because those caps exist to bound many identities together.
- **Network-level impacts.**
  - Total network shutdown.
  - Shutdown of a target or set of target nodes.
  - Sustained degradation of consensus.
  - A peer without stake obtaining resources reserved for validators.
  - Influence over block production beyond one's stake share.
  - Processing mempool transactions beyond set parameters.
- **Sustained.** An effect that lasts for at least 15 minutes while the load profile of the test network runs.
- **Recover on their own.** A node recovers on its own when it resumes normal operation after a restart by its operator, with no change to code or configuration.
- **Funds directly affected.** The value an attacker can take or freeze with the reported bug, at the time the report is submitted.

## How impacts are assessed

- **IMP-1. Delays that consensus recovers from.** A delay that consensus recovers from without intervention is not permanent freezing of funds or a chain split. For example, when validators disagree on the timing of a transaction, ProposerVM rotates to a new proposer and the transaction becomes valid once its time window passes.
- **IMP-2. Measured end effect.**
  - A report on a network-level impact must measure its end effect at the observer node of the test network described below, using one of these measures:
    - which nodes shut down, and whether they recover on their own;
    - the period without confirmed transactions;
    - the votes and blocks a validator misses;
    - the resources or blocks obtained, compared with the stake share;
    - the mempool processing beyond the set parameter.
  - The effect is compared with the same network running the same load profile without the attack.
  - Resource use disproportionate to what the attacker sends is required, but it is not enough on its own. A transient peak, a message ordering or a per-message amplification ratio is not an end effect.
- **IMP-3. Degradation of consensus.** A validator's consensus is degraded when, compared with the same network without the attack, it misses votes or blocks it would otherwise produce, for a sustained period.
- For impacts involving total network shutdown, this requires that a single attack keep the network down without an automatic restart bringing it back.

## Known issues and audits

To close a report as a known issue, Ava Labs needs evidence that the issue was documented before the report arrived. Both routes can be used:

- **Public list.** Each entry has a link (audit report, GitHub issue or documentation), the asset and the date of discovery.
- **Private known issues.** Ava Labs does not publish all of its known issues, so an issue can be known even when it is not listed on this page.
  - An issue is known if Ava Labs knew about it before the report was submitted and can show it, including when a fix exists but is not deployed yet.
  - As part of the closure, Ava Labs shares with Immunefi a dated record from before the submission, such as an internal ticket, a pull request, a scan result, an earlier report, an audit report, an email or a chat message.
  - Immunefi reviews the record and keeps it confidential. A researcher who disagrees with the closure can request mediation.
  - A report that shows the exploit still works against a fix that is already deployed on mainnet is not a known issue.
Audits: [https://github.com/ava-labs/audits](https://github.com/ava-labs/audits). Unfixed findings in a published audit report count as known issues, even when they are not on the public list.

## Proof of concept requirements

Every report needs a proof of concept, in addition to Immunefi's general PoC guidelines. Reports on network-level impacts must also run on the test network described below.

### All reports

- **POC-1. Real code, no mocks.** The proof of concept must call the real in-scope code. Tests that replace in-scope components with mocks or stubs, and calculations that never call project code, do not prove an impact. For ICM contracts, use the tagged release or the deployed contracts.
- **POC-2. Starting state reachable on mainnet.**
  - The starting state must be reachable on current mainnet by an unprivileged actor using valid transactions, and the report must describe the steps that reach it.
  - States that the protocol's rules make unreachable are not accepted. Examples: a path that no longer exists after a network upgrade; a value the protocol guarantees is non-zero; honest nodes that are already split at one block height.
- **POC-3. Unmodified code.**
  - AvalancheGo proofs of concept must run unmodified code from the pinned in-scope release on default nodes, with every safeguard enabled.
  - Observation-only additions, such as extra metrics, are allowed when the report lists each one. Debug or trace log levels are not.
  - Any change that alters behavior, such as removing a throttler, using a harness without the safeguards or changing a constant, makes the proof of concept invalid.
  - State the release, the commit hash, the flags used and every change made.
- **POC-4. Runnable code.** The proof of concept must be runnable code with exact commands. A prose description of test changes is not accepted.
- **POC-5. Local testing only.** Never test on mainnet or a public testnet. Use a local network or a local fork.

### Test network for network-level impacts

- At least 11 validators, 1 attacker node and 1 observer node (a non-validating RPC node).
- One AvalancheGo instance per machine or Kubernetes node. No two in-scope nodes share a host, and no node peers over loopback.
- Each validator has at least 4 cores, 16 GB of memory and an SSD, the documented Primary Network low-stake minimum, enforced by VM size or Kubernetes resource limits. The attacker node may be larger, and the report states its specification.
- Inter-node latency of 50 ms round trip with 10 ms of jitter, injected with tc netem or an equivalent tool, or nodes spread across at least 3 cloud regions.
- Settings:
  - mainnet defaults for the pinned release;
  - plus only these reference overrides: network ID and genesis; the settings that connect the nodes (bootstrap IPs and IDs, public IP, ports, staking key files); an upgrade file, staking parameters and fee parameters that match mainnet; logging at info level; metrics enabled; and, only for a bug in graft/subnet-evm, the settings to track the L1 and the Subnet-EVM plugin built from the same release;
  - not allowed: proposervm-min-block-delay=0s, proposervm-use-current-height, debug or trace log levels, disabled sybil protection, the admin API, and any throttler override.
- A load profile running for the whole test:
  - C-Chain transfers and contract calls at 40 transactions per second, using tests/load;
  - P-Chain and X-Chain transactions at 5 transactions per second, from the Antithesis workload generator.
- The attacker node acts as an unprivileged peer, and reaches validators only the way any peer can on mainnet. POC-3 does not apply to it: the attacker node can run modified code. Where the attack needs stake, as in influence over block production, it is a validator, and the report states its stake share.
- Where an impact requires a sustained effect, the test runs long enough to show it, as defined under "Definitions" above.

## Rewards

- [blockchain_dlt] Critical: maxReward=$30,000, minReward=$10,000, rewardCalculationPercentage=0, rewardModel=range
- [blockchain_dlt] High: maxReward=$10,000, minReward=$5,000, rewardModel=range
- [blockchain_dlt] Medium: fixedReward=$5,000, rewardModel=fixed
- [blockchain_dlt] Low: fixedReward=$1,000, rewardModel=fixed
- [smart_contract] Critical: maxReward=$30,000, minReward=$10,000, rewardCalculationPercentage=10, rewardModel=range
- [smart_contract] High: maxReward=$10,000, minReward=$5,000, rewardModel=range
- [smart_contract] Medium: fixedReward=$5,000, rewardModel=fixed

## Reward notes

__Rewards by impact (Blockchain/DLT)__

Each impact is listed at its highest severity. Where a downgrade condition applies, the lower amount or severity replaces the listed one.

| Impact | Severity | Reward and downgrade conditions |
| --- | --- | --- |
| Ability to exfiltrate a node's staking keys (TLS or BLS) without direct machine access | Critical | USD 30,000 |
| Direct loss of funds | Critical | 10% of the funds directly affected, minimum USD 10,000, maximum USD 30,000 |
| Permanent freezing of funds (fix requires hardfork) | Critical | 10% of the funds directly affected, minimum USD 10,000, maximum USD 30,000 |
| Unintended permanent chain split requiring hard fork (network partition requiring hard fork) | Critical | USD 30,000 |
| Network not being able to confirm new transactions (total network shutdown) | Critical | USD 30,000 when the shutdown spreads on its own and recovery requires a patch or network upgrade. Downgrade conditions: USD 20,000 when the attacker must target nodes one by one and recovery requires a patch or network upgrade; USD 15,000 when nodes recover on their own but the attacker keeps the network down by repeating the attack; USD 10,000 when a single attacker action halts the network, nodes recover on their own, and the attack cannot be repeated |
| A peer without stake obtains resources reserved for validators, or exceeds the aggregate caps on non-validator peers | High | USD 5,000 to 10,000 |
| Sustained degradation of consensus on a Primary Network validator that remains online | High | USD 5,000 to 10,000 |
| Influence over block production, timing or proposer selection of at least 5 times one's stake share | High | USD 5,000 to 10,000. Downgrade conditions: from 2 to under 5 times one's stake share, Low (USD 1,000); under 2 times, informational with no reward |
| Unintended chain split (network partition) | High | USD 5,000 to 10,000 |
| Causing network processing nodes to process transactions from the mempool beyond set parameters | High | USD 5,000 |
| Ability to display arbitrary logs to users | Medium | USD 5,000 |
| A bug in the respective layer 1 network code that results in unintended smart contract behavior with no concrete funds at direct risk | Medium | USD 5,000 |
| Shutdown of a target or set of target nodes without brute force actions, but does not shut down the network | Medium | USD 5,000 |
| Modification of transaction fees outside of design parameters | Low | USD 1,000 |

__How rewards are calculated__

- **Funds at risk.**
  - Critical impacts that put funds at risk pay 10% of the funds directly affected, with a minimum of USD 10,000 and a maximum of USD 30,000. This covers direct loss and permanent freezing on Blockchain/DLT assets, and theft, permanent freezing and insolvency on smart contracts.
  - The funds are valued at the time the report is submitted.
  - A report needs at least USD 100,000 of funds directly affected to be paid as Critical. Below that, it is paid as High: 10% of the funds directly affected, with a minimum of USD 5,000 and a maximum of USD 10,000.
  - Example: a bug that can take USD 250,000 pays USD 25,000; one that can take USD 60,000 is paid as High, USD 6,000.
  - The minimum exists so that a researcher has no reason to hold a Critical bug until more funds are at risk. It is paid even when the funds affected are low, as long as they meet the threshold above.
- **Impacts with no funds at risk.** They pay the amounts in the table above.
- **Temporary freezing of funds (smart contracts).**
  - The reward is 10% of the frozen funds for the first 24 hours, and doubles for every additional 24 hours the funds stay frozen (20% at 48 hours, 40% at 72 hours).
  - The frozen value is calculated at the time the report is submitted.
  - The reward is never below USD 5,000 and never above USD 10,000.
- **Repeatable attacks.**
  - If the smart contract where the vulnerability exists can be upgraded or paused, the funds at risk count the first attack at 100%, then 25% less for every 24 hours each later attack needs after the first, rounded down.
  - For a contract that cannot be upgraded or paused, the cumulative impact of the repeated attacks counts, up to the Critical maximum.
- **Payment.**
  - Ava Labs pays rewards directly, in USDC on Ethereum or the Avalanche C-Chain, after the KYC described in the Program Overview.
  - Rewards are denominated in USD.

## Out of scope (program-specific)

These rules add to Immunefi's default out-of-scope list.

## Out of scope

- **OOS-1. Network-level floods.**
  - Network-level denial of service against the P2P layer is out of scope: connection floods, message floods, and any attack that exhausts file descriptors, memory or bandwidth by sending a large volume of traffic.
  - This includes preventing a node from connecting to the P2P network through brute-force networking attacks, such as a SYN flood from a botnet.
  - A crash caused by a single malformed message is not a flood. It is assessed against the impacts in scope.
- **OOS-2. Sybil attacks.** Sybil attacks, as defined in the Impacts in Scope section, are out of scope on every asset. Exceeding the aggregate caps on non-validator peers is assessed under the High impact in scope.
- **OOS-3. Node APIs.**
  - Denial of service, OOM or panic on any HTTP or RPC API exposed by AvalancheGo is out of scope. This includes any use of the node's HTTP API through its intended mediums: with direct machine access, or through explicitly opened RPC ports.
  - It covers HTTP requests that cause a node panic, an OOM, increased disk usage or an unhealthy node.
  - APIs that are disabled or local-only under mainnet defaults, such as the Warp API and the admin API, are out of scope when an operator enables or exposes them.
- **OOS-4. Node configuration and operation.** The following are out of scope:
  - misconfigurations of AvalancheGo nodes running on the Avalanche Network;
  - impacts that occur only on a non-default node;
  - a change an operator makes to its own node's configuration after a network upgrade has activated, which affects only that node, even when it then rejects valid blocks;
  - node behavior caused by local disk failures;
  - compile-time or runtime errors on unsupported hardware or operating systems;
  - failure to perform NAT hole punching on specific router hardware.
- **OOS-5. Control of network infrastructure.** Consensus liveness failures that require control of network infrastructure, such as BGP hijacking, are out of scope.
- **OOS-6. Disclosed bugs and dependencies.**
  - A bug publicly disclosed in an asset in scope, or in one of its dependencies, is out of scope.
  - For Coreth, Subnet-EVM and libevm, this includes bugs publicly disclosed in go-ethereum, and bugs publicly disclosed in Subnet-EVM that affect Coreth, or the reverse.
  - A vulnerability in a third-party library that has not been publicly disclosed remains in scope when it is reachable through in-scope code and produces a listed impact on a default node.
- **OOS-7. Features not activated on mainnet.** Code paths for features that are not activated on Avalanche mainnet are out of scope until activation, unless Ava Labs has publicly stated that the code will be activated without further changes.
- **OOS-8. Example and untagged ICM contracts.**
  - Contracts that carry the header "THIS IS AN EXAMPLE CONTRACT THAT USES UN-AUDITED CODE. DO NOT USE THIS CODE IN PRODUCTION" are out of scope.
  - ICM contracts are in scope only at the release tags listed in Assets in Scope. Code without a release tag is in scope only if Ava Labs has publicly stated that it will be deployed without further changes.
- **OOS-9. Other Ava Labs products.**
  - Only the assets listed in Assets in Scope are covered by this program. Other Ava Labs products and repositories are not, including the Core wallet (browser extension and mobile app) and ava-labs/Simplex.
  - Report issues in Core and other products to the separate Ava Labs program on Immunefi.
- **OOS-10. Actors harming only themselves, and privileged roles.**
  - An attack in which a validator, relayer or genesis allocation holder harms only its own stake, funds or rewards is out of scope. For example, a relayer that sets its own reward address to the zero address.
  - Attacks that require a privileged role, such as the FeeManager admin, are out of scope under [Immunefi's standard for privileged addresses](https://immunefisupport.zendesk.com/hc/en-us/articles/27383440951313), with two exceptions:
    - a vulnerability that lets an account without the role obtain it;
    - a logic error in a privileged function that causes a listed impact.
  - A value that a privileged function accepts but that crashes the nodes processing it is a logic error.
- **OOS-11. Losses only the user causes.** Losses that fall only on the user who made the transaction or setup, and that no other party can cause or induce, are out of scope. For example, sending funds to an address whose private key nobody holds.
- **OOS-12. Delegation risk.** Delegators accept that the validator they delegate to can block its own removal, for example through a reverting owner contract or a reverting refund, and that this delays or prevents the return of their stake. Reports on this mechanism are out of scope.
- **OOS-13. Proofs of concept below the requirements.** Reports on network-level impacts whose proof of concept does not meet the requirements in the Impacts in Scope section are out of scope.
- **OOS-14. Third-party contracts.** Smart contracts that third parties deploy on Avalanche are out of scope, including L1s and applications built with the ICM contracts. A vulnerability in a listed ICM contract remains in scope when a third-party deployment exposes it.

## Expected behavior

The behavior below is expected and is not a vulnerability on its own. A report that shows one of these mechanisms reaching a listed impact, under the PoC requirements in the Impacts in Scope section, remains in scope.

- **EXP-1. Resource-intensive operations.** These are expected resource use:
  - node synchronization after being offline or behind;
  - initial blockchain sync or historical data loading;
  - large database migrations or reindexing;
  - batch processing of accumulated transactions or events.
- **EXP-2. P2P message accounting and decompression.**
  - Each inbound P2P message is charged against per-peer budgets for bandwidth, message count, buffered messages and CPU. Charging a message by its compressed size is expected.
  - Decompressing, parsing and verifying a highly compressed message within the configured size limits is expected resource use, and its CPU time is charged to the peer that sent it.
  - A report on this mechanism must meet IMP-2. One that shows a peer without stake obtaining resources reserved for validators meets the High impact in scope.
- **EXP-3. Stake-weighted CPU fairness.**
  - Peers with no stake receive a 1/N share of CPU time. After a non-validator peer has used its share, its further messages are deferred behind those of other peers, while validators keep a stake-proportional share.
  - Deferring messages from non-validator peers is expected.
- **EXP-4. P-Chain safeguards.**
  - The P-Chain bounds the cost of transactions and validator state changes with these safeguards:
    - a maximum transaction size of 64 KiB;
    - dynamic gas pricing that raises the gas price while usage is above target;
    - removal of underfunded L1 validators after every block, which consumes no gas;
    - caching of parsed blocks, so signature recovery runs once per unique block.
  - A new validator starts with an uptime of zero.
  - A deleted validator cannot be re-added in the same state.
- **EXP-5. ICM signature aggregation and relayers.**
  - Signature aggregation needs only a quorum of validators, so a single slow or unresponsive validator or relayer degrades only its own path.
  - Each peer has its own inbound message slots, which are not shared with other peers.
  - Duplicate Teleporter messages are ignored, and the message handler blocks resubmission.
- **EXP-6. ICTT decimal scaling and the genesis reserve.**
  - Decimal scaling lets a token with fewer decimals, such as 6-decimal USDC, serve as the 18-decimal native gas token of an L1. The contracts enforce only that the amount is non-zero, and deployers choose the decimals. The amount lost to scaling is less than one unit of the smallest denomination of the token with fewer decimals.
  - The initial reserve collateral of a native token remote is permanent backing and cannot be redeemed.
  - The redemption quota counts only tokens that were sent to a remote chain, so redeeming genesis-minted native tokens reverts by design. The ICTT test suite asserts this revert.
- **EXP-7. ICM validator manager upgrades.**
  - Upgrading a PoS validator manager from V1 to V2 is not a supported path (see MigratingFromV1.md in the ICM repository). Only PoA V1 is supported, and its nonces are always 0.
  - A nonce mismatch can be corrected with completeValidatorWeightUpdate.
  - migrateFromV1 is permissionless by design, and extensions may override it.
- **EXP-8. Protocol design choices.**
  - Under [ACP-77](https://github.com/avalanche-foundation/ACPs), an L1 validator registered with a zero balance adds weight that cannot sign. This affects that L1's connected stake and Warp quorum, and is expected because any party can increase the validator's balance on the P-Chain.
  - Under ACP-181, the P-Chain block height is pinned per 5-minute epoch, so P-Chain height cache misses occur once per epoch.
  - The minimum block delay moves toward the stake-weighted median of validator preferences.
- **EXP-9. API Host header.** As documented in the node configuration flags, API requests whose Host field is empty or an IP address are always accepted.

## Out of scope and rules

.

## Prohibited activities (program-specific)

(none)

## Known issues (0)

(none)
