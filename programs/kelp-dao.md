# Kelp DAO

- Page: https://immunefi.com/bug-bounty/kelp-dao/scope/
- Max bounty: $50,000
- KYC required: yes
- Paused: no
- Invite only: no
- Program type: Smart Contract, Websites and Applications
- PoC required for: smart_contract - critical, smart_contract - high, smart_contract - medium, smart_contract - low, websites_and_applications - critical, websites_and_applications - high, websites_and_applications - medium, websites_and_applications - low
- End date: (none)

## Assets in scope (12)

- [smart_contract] https://etherscan.io/address/0x036676389e48133B63a802f8635AD39E752D375D — LRT Deposit Pool
- [smart_contract] https://etherscan.io/address/0x349A73444b1a310BAe67ef67973022020d70020d — LRT Oracle
- [smart_contract] https://etherscan.io/address/0x3D08ccb47ccCde84755924ED6B0642F9aB30dFd2 — EthXPriceOracle
- [smart_contract] https://etherscan.io/address/0x598dbcb99711e5577ff76ef4577417197b939dfa — LRTConverter
- [smart_contract] https://etherscan.io/address/0x62De59c08eB5dAE4b7E6F7a8cAd3006d6965ec16 — LRTWithdrawalManager
- [smart_contract] https://etherscan.io/address/0x79f17234746344E0365D40be50d8d43DB9082c32 — NodeDelegator
- [smart_contract] https://etherscan.io/address/0x947Cb49334e6571ccBFEF1f1f1178d8469D65ec7 — LRT Config
- [smart_contract] https://etherscan.io/address/0xA1290d69c65A6Fe4DF752f95823fae25cB99e5A7 — rsETH
- [smart_contract] https://etherscan.io/address/0xc66830e2667bc740c0bed9a71f18b14b8c8184ba — LRTUnstakingVault
- [smart_contract] https://etherscan.io/address/0xdbc3363de051550d122d9c623cbaff441afb477c — FeeReceiver
- [websites_and_applications] https://gain.kerneldao.com/ — Gain App
- [websites_and_applications] https://kerneldao.com/kelp/ — Kelp App

## Asset notes

(none)

## Impacts in scope (27)

- [smart_contract] Critical: Direct theft of any user funds, whether at-rest or in-motion, other than unclaimed yield
- [smart_contract] Critical: Protocol insolvency
- [smart_contract] High: Permanent freezing of funds
- [smart_contract] High: Theft of unclaimed yield
- [smart_contract] Medium: Permanent freezing of unclaimed yield
- [smart_contract] Medium: Temporary freezing of funds
- [smart_contract] Medium: Unbounded gas consumption
- [smart_contract] Low: Block stuffing
- [smart_contract] Low: Contract fails to deliver promised returns, but doesn't lose value
- [websites_and_applications] Critical: Direct theft of user funds
- [websites_and_applications] Critical: Malicious interactions with an already-connected wallet, such as:
- Modifying transaction arguments or parameters
- Substituting contract addresses
- Submitting malicious transactions
- [websites_and_applications] Critical: Subdomain takeover with already-connected wallet interaction
- [websites_and_applications] High: Changing sensitive details of other users (including modifying browser local storage) without already-connected wallet interaction and with up to one click of user interaction, such as:  Email Password of the victim etc.
- [websites_and_applications] High: Execute arbitrary system commands
- [websites_and_applications] High: Injecting/modifying the static content on the target application without JavaScript (persistent), such as:  HTML injection without JavaScript Replacing existing text with arbitrary text Arbitrary file uploads, etc
- [websites_and_applications] High: Injection of malicious HTML or XSS through metadata
- [websites_and_applications] High: Retrieve sensitive data/files from a running server, such as: /etc/shadow, database passwords, blockchain keys (this does not include non-sensitive environment variables, open source code, or usernames)
- [websites_and_applications] High: Subdomain takeover without already-connected wallet interaction
- [websites_and_applications] High: Taking state-modifying authenticated actions (with or without blockchain state interaction) on behalf of other users without any interaction by that user, such as: Changing registration information, Commenting, Voting, Making trades, Withdrawals, etc.
- [websites_and_applications] Medium: Improperly disclosing confidential user information, such as:  Email address Phone number Physical address, etc.
- [websites_and_applications] Medium: Taking down the application/website
- [websites_and_applications] Low: Changing details of users (including modifying browser local storage) without already-connected wallet interaction and with significant user interaction, such as:  Iframing leading to modifying the backend/browser state (must demonstrate impact with PoC)
- [websites_and_applications] Low: Changing non-sensitive details of users (including modifying browser local storage) without already-connected wallet interaction and with up to one click of user interaction, such as: Changing the first/last name of user Enabling/disabling notifications
- [websites_and_applications] Low: Injecting/modifying the static content on the target application without JavaScript (reflected), such as: Reflected HTML injection Loading external site data
- [websites_and_applications] Low: Redirecting users to malicious websites (open redirect)
- [websites_and_applications] Low: Taking over broken or expired outgoing links, such as:  Social media handles, etc.
- [websites_and_applications] Low: Temporarily disabling user to access target site, such as:  Locking up the victim from login Cookie bombing, etc.

## Impact notes

(none)

## Rewards

- [smart_contract] Critical: fixedReward=$50,000, rewardCalculationPercentage=0, rewardModel=fixed
- [smart_contract] High: fixedReward=$20,000, rewardModel=fixed
- [smart_contract] Medium: fixedReward=$5,000, rewardModel=fixed
- [smart_contract] Low: fixedReward=$1,000, rewardModel=fixed
- [websites_and_applications] Critical: fixedReward=$50,000, otherImpactMaxReward=$50,000, rewardModel=fixed
- [websites_and_applications] High: fixedReward=$5,000, rewardModel=fixed
- [websites_and_applications] Medium: fixedReward=$2,500, rewardModel=fixed
- [websites_and_applications] Low: fixedReward=$1,000, rewardModel=fixed

## Reward notes

Rewards are distributed according to the impact of the vulnerability based on the [Immunefi Vulnerability Severity Classification System V2.3](https://immunefi.com/immunefi-vulnerability-severity-classification-system-v2-3/). 

__Reward Amounts__

All rewards are flat amounts per severity level, as listed in the rewards table. Critical reports are rewarded USD 50,000 for both smart contracts and websites and applications.

__Repeatable Attack Limitations__

If the smart contract where the vulnerability exists can be upgraded or paused, only the initial attack will be considered for a reward.

__Reward Payment Terms__

Payouts are handled by the Kelp DAO team directly and are denominated in USD. However, payments are done in USDC on Ethereum.

The calculation of the net amount rewarded is based on the average price between CoinMarketCap.com and CoinGecko.com at the time the bug report was submitted. No adjustments are made based on liquidity availability.

## Out of scope (program-specific)

Domains and subdomains other than the listed Websites & Apps assets are out of scope, including kelpdao.xyz and its subdomains and any retired or decommissioned subdomains.

## Out of scope and rules

(none)

## Prohibited activities (program-specific)

(none)

## Known issues (12)

- ChainlinkPriceOracle has no freshness checks and prices no supported asset - ChainlinkPriceOracle.getAssetPrice reads latestRoundData() without staleness, round-completeness or sign checks. It has not been mapped to any supported asset in LRTOracle.assetPriceOracle since January 2024. stETH and ETH are priced by OneETHPriceOracle, and ETHx by EthXPriceOracle. Reports that a stale, zero or negative Chainlink price, or an L2 sequencer outage, affects deposits, withdrawals or the rsETH price are variants of this known issue. (https://kerneldao.com/kelp/audits/smartcontracts/Bailsec_rsETH_november.pdf)
- Deposit referralId is an unvalidated, informational tag - depositETH and depositAsset accept any string as referralId and only include it in the ETHDeposit and AssetDeposit events. Minting, pricing, deposit limits and fees never read it, and it is not used for rewards or attribution. Any caller, or any interface acting for the user, can set it to any value without changing what the user deposits or receives. Reports that a referral ID can be injected, overwritten, spoofed or set from a URL parameter are variants of this known issue. (https://github.com/Kelp-DAO/LRT-rsETH/blob/3dded885f6f797f5959aff449c3a30c5cbb6ce23/contracts/LRTDepositPool.sol#L76-L118)
- Downside circuit breaker anchors to the highest recorded price - If a new price is more than pricePercentageLimit below highestRsethPrice, _updateRsETHPrice pauses the deposit pool, the withdrawal manager and the oracle, and does not store the price. highestRsethPrice is never lowered, the check also applies to updateRSETHPriceAsManager, and any caller re-triggers the pause while the condition persists. This is intended: the protocol stays paused until the cause is established. A recognised loss is recorded by the admin setting the limit just above the drop, followed by a manager update and an unpause, which keeps the breaker armed against further drops from the peak. Reports that the breaker can be re-triggered after an unpause, that the manager alone cannot record a loss, or that the limit must be disabled to resume, are variants of this known issue. (https://github.com/Kelp-DAO/LRT-rsETH/blob/3dded885f6f797f5959aff449c3a30c5cbb6ce23/contracts/LRTOracle.sol#L269-L291)
- Instant withdrawals draw from the unstaking vault above the queued-withdrawal buffer - When the manager enables instant withdrawal for an asset, instantWithdrawal pays from the unstaking vault up to the vault balance minus the operator-set queuedWithdrawalsBuffer. It does not check assetsCommitted, which is reserved against total protocol holdings, not the vault balance. An instant withdrawal can therefore reduce the vault balance available to the request at the head of the withdrawal queue until operators refill the vault. Allocating vault liquidity between instant and queued withdrawals is an operational decision. Reports that instant withdrawals can delay or "brick" the withdrawal queue are variants of this known issue. (https://kerneldao.com/kelp/audits/smartcontracts/Bailsec_rsETH_november.pdf)
- Native restaking: a validator that exits or is slashed before its withdrawal-credential proof stays in stakedButUnverifiedNativeETH - NodeDelegator.stake32Eth adds 32 ETH to stakedButUnverifiedNativeETH, which is reduced only when verifyWithdrawalCredentials succeeds. EigenPod rejects a credential proof once a validator has an exit epoch, so a validator that exits or is slashed before its proof stays in the counter, and its balance is counted a second time once it is swept to the EigenPod and checkpointed. There is no on-chain write-down of the counter. A voluntary exit requires the validator's signing key, held by the node operators, and slashing requires a slashable offense by the protocol's own validator. Withdrawal credentials are proven before a validator can exit. Reports of phantom or double-counted TVL from unproven validators, credential front-running by the validator key holder, deposits with invalid signature data, or a node delegator that cannot be removed while the counter is non-zero, are variants of this known issue. (https://kerneldao.com/kelp/audits/smartcontracts/SigmaPrime_5.pdf)
- Protocol fee base: every increase in ETH backing per rsETH, including value left by capped withdrawal payouts - At each update, the protocol fee is protocolFeeInBPS of the amount by which total ETH backing exceeds rsETH supply times the stored price. In other words, it is charged on every increase in ETH backing per rsETH that the update observes. Queued withdrawals are paid the lower of their request-time and unlock-time value, and the request's full rsETH is burned at unlock. Value above the payout remains as backing for the remaining holders and is fee-bearing at the next update, like any other increase. The fee is not defined as a share of rewards entering the protocol, and the order of price updates and unlocks can change which increase a given amount is measured in. Reports that the fee is charged twice, is charged on yield forfeited by queued withdrawers, or depends on the ordering of updates and unlocks, are variants of this known issue. (https://github.com/Kelp-DAO/LRT-rsETH/blob/3dded885f6f797f5959aff449c3a30c5cbb6ce23/contracts/LRTOracle.sol#L231-L250)
- Protocol fee mint limits: a price update reverts when the fee mint does not fit within either daily limit - When the rsETH price rises, _updateRsETHPrice mints the protocol fee to the treasury. The mint is bounded by the oracle's maxFeeMintAmountPerDay, and also by the token's maxMintAmountPerDay, which RSETH.mint applies to every minter, including user deposits. If the fee mint does not fit within either limit, the whole update reverts and the stored price is unchanged until the period resets or the manager adjusts the limit. Both limits and the revert are intentional: a fee that does not fit is not clamped, skipped or deferred. Reports that a depositor can fill the daily mint cap, or that a donation or large reward can exceed the fee limit, in order to delay a price update or block deposits for the rest of the period, are variants of this known issue. (https://kerneldao.com/kelp/audits/smartcontracts/Bailsec_rsETH_november.pdf)
- Unlocked withdrawal funds, including the Aave position, are not part of rsETH backing - After unlockQueue burns a request's rsETH, the unlocked assets back fixed payouts and are held by LRTWithdrawalManager. When the Aave integration is enabled, part of that ETH is deposited in Aave. These funds are excluded from the rsETH price. Reports that the Aave balance should count toward rsETH backing, or that the rsETH price ignores a loss inside Aave, are variants of this known issue. (https://github.com/Kelp-DAO/LRT-rsETH/blob/3dded885f6f797f5959aff449c3a30c5cbb6ce23/contracts/LRTDepositPool.sol#L467-L500)
- Withdrawal claims funded from Aave depend on the Aave WETH reserve's liquidity - When the Aave integration is enabled, ETH unlocked for withdrawal requests is supplied to Aave v3. completeWithdrawal pays from the withdrawal manager's native ETH first and withdraws only the shortfall from Aave principal. If the Aave WETH reserve lacks withdrawable liquidity, for example at very high utilization or while the reserve is paused, a claim that needs Aave liquidity reverts in full. The request stays unlocked, its payout stays fixed, and it can be completed once liquidity is available. Claims are paid in the order completions are submitted. When Aave rejects a supply, newly unlocked ETH stays in the contract. Disabling the integration withdraws the whole position, so it also needs reserve liquidity. aaveHealthCheck verifies accounting integrity (recorded principal against the aWETH balance), not reserve liquidity, which is monitored separately. Reports that an Aave liquidity shortfall freezes withdrawal claims, that claims are first-come, first-served when Aave liquidity is short, or that the health check does not measure reserve liquidity, are variants of this known issue. (https://github.com/Kelp-DAO/LRT-rsETH/blob/3dded885f6f797f5959aff449c3a30c5cbb6ce23/contracts/LRTWithdrawalManager.sol#L699-L738)
- Withdrawal queue: strict first-in, first-out unlocking - unlockQueue processes requests in submission order and stops at the first request the unstaking vault cannot cover. There is no skip, no cancel and no out-of-order unlock. initiateWithdrawal checks a request against total protocol holdings minus outstanding commitments, not against the vault balance, and operators refill the vault from those holdings. A large request can therefore delay later requests until it is funded. Its rsETH is burned at unlock, and it is paid the lower of its request-time and unlock-time value. Delays caused by available liquidity are out of scope. Reports of "head-of-line blocking", a "queue freeze" or an "unaffordable front request" are variants of this known issue. (https://github.com/Kelp-DAO/LRT-rsETH/blob/3dded885f6f797f5959aff449c3a30c5cbb6ce23/contracts/LRTWithdrawalManager.sol#L770-L816)
- rsETH price: deposits and withdrawal requests use the last stored price - The rsETH price is stored by LRTOracle and refreshed by updateRSETHPrice(), which anyone can call, and by the manager. Deposits, withdrawal requests and unlocks use the last stored price, not a price computed in the same transaction. A depositor who enters before an upward update receives a share of value that accrued before entry, and a withdrawal requested before an update is quoted at the earlier price. Instant withdrawal is available only for assets the manager enables, and carries a fee. Reports that a deposit, withdrawal request or instant withdrawal can be timed around a price update ("sandwich", "front-run", "stale price arbitrage"), or that core functions should update the price first, are variants of this known issue. (https://kerneldao.com/kelp/audits/smartcontracts/Bailsec_rsETH_november.pdf)
- stETH and ETH are valued at 1 ETH - OneETHPriceOracle returns a constant 1e18 for stETH and ETH. stETH is valued at its redemption value through Lido's withdrawal queue, not at a secondary-market price. A market discount on stETH does not change the rsETH price or withdrawal payouts. Losses that reduce stETH balances, such as a Lido negative rebase, do. Reports that a stETH depeg allows deposits or withdrawals at an inflated price, or that the protocol should mark stETH to market, are variants of this known issue. (https://github.com/Kelp-DAO/LRT-rsETH/blob/3dded885f6f797f5959aff449c3a30c5cbb6ce23/contracts/oracles/OneETHPriceOracle.sol#L10-L12)
