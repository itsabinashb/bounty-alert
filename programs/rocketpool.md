# Rocket Pool

- Page: https://immunefi.com/bug-bounty/rocketpool/scope/
- Max bounty: $150,000
- KYC required: yes
- Paused: no
- Invite only: no
- Program type: Smart Contract
- PoC required for: smart_contract - critical, smart_contract - high, smart_contract - medium
- End date: (none)

## Assets in scope (76)

- [smart_contract] https://github.com/rocket-pool/rocketpool/blob/v1.4.1/contracts/contract/RocketBase.sol — Base contract inherited by all network contracts, providing RocketStorage access and access-control modifiers
- [smart_contract] https://github.com/rocket-pool/rocketpool/blob/v1.4.1/contracts/contract/RocketStorage.sol — Central eternal storage contract holding all network state and contract address registrations
- [smart_contract] https://github.com/rocket-pool/rocketpool/blob/v1.4.1/contracts/contract/RocketVault.sol — Vault holding ETH, RPL and rETH balances on behalf of network contracts, isolated from upgrades
- [smart_contract] https://github.com/rocket-pool/rocketpool/blob/v1.4.1/contracts/contract/auction/RocketAuctionManager.sol — Auction manager for selling slashed RPL for ETH
- [smart_contract] https://github.com/rocket-pool/rocketpool/blob/v1.4.1/contracts/contract/dao/RocketDAOProposal.sol — Shared proposal management (creation, voting, execution) for the oDAO and Security Council
- [smart_contract] https://github.com/rocket-pool/rocketpool/blob/v1.4.1/contracts/contract/dao/node/RocketDAONodeTrusted.sol — Oracle DAO (oDAO) membership and state
- [smart_contract] https://github.com/rocket-pool/rocketpool/blob/v1.4.1/contracts/contract/dao/node/RocketDAONodeTrustedActions.sol — Oracle DAO member actions (join, leave, challenge, bond handling)
- [smart_contract] https://github.com/rocket-pool/rocketpool/blob/v1.4.1/contracts/contract/dao/node/RocketDAONodeTrustedProposals.sol — Oracle DAO proposal types and execution
- [smart_contract] https://github.com/rocket-pool/rocketpool/blob/v1.4.1/contracts/contract/dao/node/RocketDAONodeTrustedUpgrade.sol — Oracle DAO network contract upgrade management, with Security Council veto
- [smart_contract] https://github.com/rocket-pool/rocketpool/blob/v1.4.1/contracts/contract/dao/node/settings/RocketDAONodeTrustedSettings.sol — Base contract for Oracle DAO settings
- [smart_contract] https://github.com/rocket-pool/rocketpool/blob/v1.4.1/contracts/contract/dao/node/settings/RocketDAONodeTrustedSettingsMembers.sol — Oracle DAO member settings (quorum, bond, challenge parameters)
- [smart_contract] https://github.com/rocket-pool/rocketpool/blob/v1.4.1/contracts/contract/dao/node/settings/RocketDAONodeTrustedSettingsMinipool.sol — Oracle DAO minipool settings (scrub period, cancellation quorum)
- [smart_contract] https://github.com/rocket-pool/rocketpool/blob/v1.4.1/contracts/contract/dao/node/settings/RocketDAONodeTrustedSettingsProposals.sol — Oracle DAO proposal settings (cooldown, vote and execution windows)
- [smart_contract] https://github.com/rocket-pool/rocketpool/blob/v1.4.1/contracts/contract/dao/node/settings/RocketDAONodeTrustedSettingsRewards.sol — Oracle DAO rewards settings
- [smart_contract] https://github.com/rocket-pool/rocketpool/blob/v1.4.1/contracts/contract/dao/protocol/RocketDAOProtocol.sol — Protocol DAO (pDAO) entry point and bootstrap mode
- [smart_contract] https://github.com/rocket-pool/rocketpool/blob/v1.4.1/contracts/contract/dao/protocol/RocketDAOProtocolActions.sol — Protocol DAO actions
- [smart_contract] https://github.com/rocket-pool/rocketpool/blob/v1.4.1/contracts/contract/dao/protocol/RocketDAOProtocolProposal.sol — Protocol DAO on-chain proposal lifecycle and voting
- [smart_contract] https://github.com/rocket-pool/rocketpool/blob/v1.4.1/contracts/contract/dao/protocol/RocketDAOProtocolProposals.sol — Protocol DAO proposal types and execution (settings, treasury, Security Council)
- [smart_contract] https://github.com/rocket-pool/rocketpool/blob/v1.4.1/contracts/contract/dao/protocol/RocketDAOProtocolVerifier.sol — Optimistic fraud-proof verification of Protocol DAO voting power trees
- [smart_contract] https://github.com/rocket-pool/rocketpool/blob/v1.4.1/contracts/contract/dao/protocol/settings/RocketDAOProtocolSettings.sol — Base contract for Protocol DAO settings
- [smart_contract] https://github.com/rocket-pool/rocketpool/blob/v1.4.1/contracts/contract/dao/protocol/settings/RocketDAOProtocolSettingsAuction.sol — Protocol DAO auction settings
- [smart_contract] https://github.com/rocket-pool/rocketpool/blob/v1.4.1/contracts/contract/dao/protocol/settings/RocketDAOProtocolSettingsDeposit.sol — Protocol DAO deposit pool settings
- [smart_contract] https://github.com/rocket-pool/rocketpool/blob/v1.4.1/contracts/contract/dao/protocol/settings/RocketDAOProtocolSettingsInflation.sol — Protocol DAO RPL inflation settings
- [smart_contract] https://github.com/rocket-pool/rocketpool/blob/v1.4.1/contracts/contract/dao/protocol/settings/RocketDAOProtocolSettingsMegapool.sol — Protocol DAO megapool settings
- [smart_contract] https://github.com/rocket-pool/rocketpool/blob/v1.4.1/contracts/contract/dao/protocol/settings/RocketDAOProtocolSettingsMinipool.sol — Protocol DAO minipool settings
- [smart_contract] https://github.com/rocket-pool/rocketpool/blob/v1.4.1/contracts/contract/dao/protocol/settings/RocketDAOProtocolSettingsNetwork.sol — Protocol DAO network settings (balances, prices, fees, commission)
- [smart_contract] https://github.com/rocket-pool/rocketpool/blob/v1.4.1/contracts/contract/dao/protocol/settings/RocketDAOProtocolSettingsNode.sol — Protocol DAO node operator settings
- [smart_contract] https://github.com/rocket-pool/rocketpool/blob/v1.4.1/contracts/contract/dao/protocol/settings/RocketDAOProtocolSettingsProposals.sol — Protocol DAO proposal settings (vote phases, quorum, bonds)
- [smart_contract] https://github.com/rocket-pool/rocketpool/blob/v1.4.1/contracts/contract/dao/protocol/settings/RocketDAOProtocolSettingsRewards.sol — Protocol DAO rewards settings (claimer percentages, interval)
- [smart_contract] https://github.com/rocket-pool/rocketpool/blob/v1.4.1/contracts/contract/dao/protocol/settings/RocketDAOProtocolSettingsSecurity.sol — Protocol DAO Security Council settings
- [smart_contract] https://github.com/rocket-pool/rocketpool/blob/v1.4.1/contracts/contract/dao/security/RocketDAOSecurity.sol — Security Council membership and state
- [smart_contract] https://github.com/rocket-pool/rocketpool/blob/v1.4.1/contracts/contract/dao/security/RocketDAOSecurityActions.sol — Security Council member actions (join, leave, kick)
- [smart_contract] https://github.com/rocket-pool/rocketpool/blob/v1.4.1/contracts/contract/dao/security/RocketDAOSecurityProposals.sol — Security Council proposal types and execution
- [smart_contract] https://github.com/rocket-pool/rocketpool/blob/v1.4.1/contracts/contract/dao/security/RocketDAOSecurityUpgrade.sol — Security Council contract upgrade proposals and veto
- [smart_contract] https://github.com/rocket-pool/rocketpool/blob/v1.4.1/contracts/contract/deposit/RocketDepositPool.sol — Deposit pool accepting user ETH deposits and assigning ETH to the validator queue
- [smart_contract] https://github.com/rocket-pool/rocketpool/blob/v1.4.1/contracts/contract/megapool/RocketMegapoolDelegate.sol — Megapool delegate implementing node operator validator management, distribution and exits
- [smart_contract] https://github.com/rocket-pool/rocketpool/blob/v1.4.1/contracts/contract/megapool/RocketMegapoolDelegateBase.sol — Base contract for megapool delegate implementations
- [smart_contract] https://github.com/rocket-pool/rocketpool/blob/v1.4.1/contracts/contract/megapool/RocketMegapoolFactory.sol — Factory deploying per-node megapool proxy contracts
- [smart_contract] https://github.com/rocket-pool/rocketpool/blob/v1.4.1/contracts/contract/megapool/RocketMegapoolManager.sol — Megapool manager for validator registration and beacon state proof submission
- [smart_contract] https://github.com/rocket-pool/rocketpool/blob/v1.4.1/contracts/contract/megapool/RocketMegapoolPenalties.sol — Oracle DAO-applied megapool penalties
- [smart_contract] https://github.com/rocket-pool/rocketpool/blob/v1.4.1/contracts/contract/megapool/RocketMegapoolProxy.sol — Per-node megapool proxy forwarding calls to the megapool delegate
- [smart_contract] https://github.com/rocket-pool/rocketpool/blob/v1.4.1/contracts/contract/megapool/RocketMegapoolStorageLayout.sol — Shared storage layout for megapool proxy and delegate
- [smart_contract] https://github.com/rocket-pool/rocketpool/blob/v1.4.1/contracts/contract/minipool/RocketMinipoolBase.sol — Minipool proxy base forwarding calls to the minipool delegate
- [smart_contract] https://github.com/rocket-pool/rocketpool/blob/v1.4.1/contracts/contract/minipool/RocketMinipoolBondReducer.sol — Minipool bond reduction process
- [smart_contract] https://github.com/rocket-pool/rocketpool/blob/v1.4.1/contracts/contract/minipool/RocketMinipoolDelegate.sol — Minipool delegate implementing legacy minipool validator logic
- [smart_contract] https://github.com/rocket-pool/rocketpool/blob/v1.4.1/contracts/contract/minipool/RocketMinipoolFactory.sol — Factory deploying minipool contracts
- [smart_contract] https://github.com/rocket-pool/rocketpool/blob/v1.4.1/contracts/contract/minipool/RocketMinipoolManager.sol — Minipool registry and lifecycle management
- [smart_contract] https://github.com/rocket-pool/rocketpool/blob/v1.4.1/contracts/contract/minipool/RocketMinipoolPenalty.sol — Minipool penalty rates
- [smart_contract] https://github.com/rocket-pool/rocketpool/blob/v1.4.1/contracts/contract/minipool/RocketMinipoolQueue.sol — Legacy minipool deposit queue
- [smart_contract] https://github.com/rocket-pool/rocketpool/blob/v1.4.1/contracts/contract/minipool/RocketMinipoolStorageLayout.sol — Shared storage layout for minipool base and delegate
- [smart_contract] https://github.com/rocket-pool/rocketpool/blob/v1.4.1/contracts/contract/network/RocketNetworkBalances.sol — Oracle DAO submission of network ETH and rETH balances
- [smart_contract] https://github.com/rocket-pool/rocketpool/blob/v1.4.1/contracts/contract/network/RocketNetworkFees.sol — Network node commission fee calculation
- [smart_contract] https://github.com/rocket-pool/rocketpool/blob/v1.4.1/contracts/contract/network/RocketNetworkPenalties.sol — Oracle DAO submission of network penalties
- [smart_contract] https://github.com/rocket-pool/rocketpool/blob/v1.4.1/contracts/contract/network/RocketNetworkPrices.sol — Oracle DAO submission of the RPL price
- [smart_contract] https://github.com/rocket-pool/rocketpool/blob/v1.4.1/contracts/contract/network/RocketNetworkRevenues.sol — Network revenue split between node operators, rETH holders and the pDAO
- [smart_contract] https://github.com/rocket-pool/rocketpool/blob/v1.4.1/contracts/contract/network/RocketNetworkSnapshots.sol — Block-number based snapshot storage for historical values
- [smart_contract] https://github.com/rocket-pool/rocketpool/blob/v1.4.1/contracts/contract/network/RocketNetworkSnapshotsTime.sol — Timestamp based snapshot storage for historical values
- [smart_contract] https://github.com/rocket-pool/rocketpool/blob/v1.4.1/contracts/contract/network/RocketNetworkVoting.sol — Voting power and delegation for the Protocol DAO
- [smart_contract] https://github.com/rocket-pool/rocketpool/blob/v1.4.1/contracts/contract/node/RocketNodeDeposit.sol — Node operator ETH deposits for creating validators and credit handling
- [smart_contract] https://github.com/rocket-pool/rocketpool/blob/v1.4.1/contracts/contract/node/RocketNodeDistributor.sol — Per-node fee distributor proxy
- [smart_contract] https://github.com/rocket-pool/rocketpool/blob/v1.4.1/contracts/contract/node/RocketNodeDistributorDelegate.sol — Fee distributor delegate splitting execution layer rewards between node and rETH
- [smart_contract] https://github.com/rocket-pool/rocketpool/blob/v1.4.1/contracts/contract/node/RocketNodeDistributorFactory.sol — Factory deploying per-node fee distributor proxies
- [smart_contract] https://github.com/rocket-pool/rocketpool/blob/v1.4.1/contracts/contract/node/RocketNodeDistributorStorageLayout.sol — Shared storage layout for fee distributor proxy and delegate
- [smart_contract] https://github.com/rocket-pool/rocketpool/blob/v1.4.1/contracts/contract/node/RocketNodeManager.sol — Node operator registration and node settings
- [smart_contract] https://github.com/rocket-pool/rocketpool/blob/v1.4.1/contracts/contract/node/RocketNodeStaking.sol — Node operator RPL staking, unstaking and withdrawal
- [smart_contract] https://github.com/rocket-pool/rocketpool/blob/v1.4.1/contracts/contract/rewards/RocketClaimDAO.sol — Protocol DAO treasury and recurring payment contracts
- [smart_contract] https://github.com/rocket-pool/rocketpool/blob/v1.4.1/contracts/contract/rewards/RocketMerkleDistributorMainnet.sol — Merkle distributor for node operator RPL and ETH reward claims
- [smart_contract] https://github.com/rocket-pool/rocketpool/blob/v1.4.1/contracts/contract/rewards/RocketRewardsPool.sol — Rewards interval submission and distribution of RPL inflation and smoothing pool rewards
- [smart_contract] https://github.com/rocket-pool/rocketpool/blob/v1.4.1/contracts/contract/rewards/RocketSmoothingPool.sol — Smoothing pool holding pooled execution layer rewards
- [smart_contract] https://github.com/rocket-pool/rocketpool/blob/v1.4.1/contracts/contract/token/RocketTokenRETH.sol — rETH liquid staking token
- [smart_contract] https://github.com/rocket-pool/rocketpool/blob/v1.4.1/contracts/contract/token/RocketTokenRPL.sol — RPL token with inflation
- [smart_contract] https://github.com/rocket-pool/rocketpool/blob/v1.4.1/contracts/contract/util/AddressQueueStorage.sol — Address queue storage helper for RocketStorage data
- [smart_contract] https://github.com/rocket-pool/rocketpool/blob/v1.4.1/contracts/contract/util/AddressSetStorage.sol — Address set storage helper for RocketStorage data
- [smart_contract] https://github.com/rocket-pool/rocketpool/blob/v1.4.1/contracts/contract/util/BeaconStateVerifier.sol — Verifier for beacon state proofs
- [smart_contract] https://github.com/rocket-pool/rocketpool/blob/v1.4.1/contracts/contract/util/LinkedListStorage.sol — A linked list storage helper for the deposit requests queue data
- [smart_contract] https://github.com/rocket-pool/rocketpool/blob/v1.4.1/contracts/contract/util/SSZ.sol — Set of utilities for working with SSZ serialisation and merkleisation

## Asset notes

The Rocket Pool explainer series provides information about how Rocket Pool works; purpose, general concepts, actors, and interactions:

__Part 1 - Overview and users of the protocol__
[https://medium.com/rocket-pool/rocket-pool-staking-protocol-part-1-8be4859e5fbd](https://medium.com/rocket-pool/rocket-pool-staking-protocol-part-1-8be4859e5fbd)

__Part 2 - The Protocol and Oracle Node DAO's__
[https://medium.com/rocket-pool/rocket-pool-staking-protocol-part-2-e0d346911fe1](https://medium.com/rocket-pool/rocket-pool-staking-protocol-part-2-e0d346911fe1)

 __Part 3 - RPL & Tokenomics__
[ https://medium.com/rocket-pool/rocket-pool-staking-protocol-part-3-3029afb57d4c](https://medium.com/rocket-pool/rocket-pool-staking-protocol-part-3-3029afb57d4c)

Rocket Pool also has quick-start guides for:

__Stakers__ [(https://medium.com/rocket-pool/rocket-pool-stakers-guide-2c5c324b1749)](https://medium.com/rocket-pool/rocket-pool-stakers-guide-2c5c324b1749) 

__Node Operators__ [(https://medium.com/rocket-pool/rocket-pool-node-quickstart-guide-d40bc3d0de6d)](https://medium.com/rocket-pool/rocket-pool-node-quickstart-guide-d40bc3d0de6d) 

Comprehensive documentation can be found here: [https://docs.rocketpool.net/guides/](https://docs.rocketpool.net/guides/) 

For additional reference, please view their GitHub here - [https://github.com/rocket-pool/rocketpool/tree/master.](https://github.com/rocket-pool/rocketpool/tree/master)

## Impacts in scope (10)

- [smart_contract] Critical: Direct theft of principal user funds exceeding $150,000 (excluding unclaimed yield), whether at-rest or in-motion
- [smart_contract] Critical: Permanent freezing of funds (cannot be rescued)
- [smart_contract] High: Direct theft of principal user funds with value > $50,000 and <$150,000 (excluding unclaimed yield), whether at-rest or in-motion
- [smart_contract] High: Direct theft of unclaimed yield, whether at-rest or in-motion
- [smart_contract] High: Manipulation of governance voting result deviating from voted outcome with cost impact
- [smart_contract] Medium: Direct theft of principal user funds with value < $50,000 (excluding unclaimed yield), whether at-rest or in-motion
- [smart_contract] Medium: Manipulation of governance voting result deviating from voted outcome
- [smart_contract] Medium: Temporary freezing of funds
- [smart_contract] Low: Griefing (e.g. no profit motive for an attacker, but damage to the users or the protocol)
- [smart_contract] Low: Manipulation to gain unfair yield or commission advantage

## Impact notes

(none)

## Rewards

- [smart_contract] Critical: maxReward=$150,000, minReward=$15,000, rewardCalculationPercentage=10, rewardModel=range
- [smart_contract] High: maxReward=$15,000, minReward=$5,000, rewardModel=range
- [smart_contract] Medium: maxReward=$5,000, rewardModel=up_to
- [smart_contract] Low: maxReward=$1,000, rewardModel=up_to

## Reward notes

Payouts are handled by the __Rocket Pool__ team directly and are denominated in USD. However, payouts are done in __RPL__.

#### Reward Calculation for Critical Level Reports

For critical smart contract bugs, the reward amount is 10% of the funds directly affected up to a maximum of **USD $150,000**. The calculation of the amount of funds at risk is based on the time and date the bug report is submitted. However, a minimum reward of **USD $15,000** is to be rewarded in order to incentivize security researchers against withholding a critical bug report.

#### Repeatable Attack Limitations

* If the smart contract where the vulnerability exists can be upgraded or paused, only the initial attack will be considered for a reward.   
* The amount of funds at risk will be calculated with the impact of the first attack being at **100%** and then a reduction of **25%** from the amount of the first attack for every \[**300 blocks\]** the attack needs for subsequent attacks from the first attack, rounded down.

#### Reward Calculation for High Level Reports

High impacts concerning theft/permanent freezing of unclaimed yield/royalties are rewarded within a range of **$5,000** to **$15,000**.  with the reward calculated based on **100%** of the funds at risk, though capped at the maximum high reward.

## Out of scope (program-specific)

Any submissions that match our known issues (https://rocketpool.net/protocol/security#known-issues) will be marked as spam.

## Out of scope and rules

.

## Prohibited activities (program-specific)

(none)

## Known issues (1)

- Known Issues (https://rocketpool.net/protocol/security#known-issues)
