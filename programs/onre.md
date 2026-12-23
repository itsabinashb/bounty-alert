# OnRe

- Page: https://immunefi.com/bug-bounty/onre/scope/
- Max bounty: $100,000
- KYC required: yes
- Paused: no
- Invite only: no
- Program type: Smart Contract
- PoC required for: smart_contract - critical, smart_contract - high, smart_contract - medium, smart_contract - low
- End date: (none)

## Assets in scope (17)

- [smart_contract] https://etherscan.io/address/0x05E6C6810003fe14231AcabFa6eD8Cb266171CEe — OnReViewFacet - Ethereum Mainnet
- [smart_contract] https://etherscan.io/address/0x16dE2129a04D815e2b0710972e95992A1eC19DfE — OnReQuoterFacet - Ethereum Mainnet
- [smart_contract] https://etherscan.io/address/0x23Cc29feF9e84BA167C019b4D2dA0F7599Ff8bde — OnReFulfillmentFacet - Ethereum Mainnet
- [smart_contract] https://etherscan.io/address/0x29A32E61DeaedFBc975D5027Aed25573aB982F9B — OnReConfigurableVaultFacet - Ethereum Mainnet
- [smart_contract] https://etherscan.io/address/0x46E35ef12FF8a5b1524ccb60c3982ffd3A7FE823 — OnReConfigFacet - Ethereum Mainnet
- [smart_contract] https://etherscan.io/address/0x4bD474E00226Dd07eA5f767FF0d4C7d5e609E3F8 — OnReAccessControlFacet - Ethereum Mainnet
- [smart_contract] https://etherscan.io/address/0x75a8A04F2d9Ea13cFF29B792ae12fE4e955BB9B5 — OnReMarketStatsFacet - Ethereum Mainnet
- [smart_contract] https://etherscan.io/address/0x796D89C8F37D3df6C91a0eCe637cc340C9fBeaF8 — ONyc Token Implementation (ManagedToken) - Ethereum Mainnet
- [smart_contract] https://etherscan.io/address/0x9222488C6CA7068b318C9bf00bb389f4F839a2A2 — OnReManagedTokenFactoryFacet - Ethereum Mainnet
- [smart_contract] https://etherscan.io/address/0xB2Ed300C275D7dABa7Abb848BD73B71499f8079f — DiamondLoupeFacet - Ethereum Mainnet
- [smart_contract] https://etherscan.io/address/0xBB76c64E065f513290E1c94F158b8346a157109D — OnRePricerFacet - Ethereum Mainnet
- [smart_contract] https://etherscan.io/address/0xa3C365fceF2d446b177D25d192A9f96A514E9fD4 — DiamondCutFacet - Ethereum Mainnet
- [smart_contract] https://etherscan.io/address/0xaD6cbfC79DA040713BFFB939f16927c15BAdc837 — ONyc (ERC1967Proxy) - Ethereum Mainnet
- [smart_contract] https://etherscan.io/address/0xab9Bdc08255eAAbc5c4e9529E937ab27C68CF30C — OnReBufferFacet - Ethereum Mainnet
- [smart_contract] https://etherscan.io/address/0xb92EA0ac8A01226ceCe07F7b4386a2022BB88763 — OnReOfferFacet - Ethereum Mainnet
- [smart_contract] https://etherscan.io/address/0xf199FC4f70a020745c41aa452A0dc43DB9a2ca2D — DiamondProxy - Ethereum Mainnet
- [smart_contract] https://solscan.io/account/onreuGhHHgVzMWSkj2oQDLDtvvGvoepBPkqyaubFcwe — OnRe Program

## Asset notes

Mentions of secrets, access tokens, API keys, private keys, etc. in Github will be considered out of scope without proof that they are in-use in production

## Impacts in scope (17)

- [smart_contract] Critical: Direct theft of any user funds, whether at-rest or in-motion, other than unclaimed yield
- [smart_contract] Critical: Direct theft of any user funds, whether at-rest or in-motion, other than unclaimed yield from an unvetted address
- [smart_contract] Critical: Manipulation of governance voting result deviating from voted outcome and resulting in a direct change from intended effect of original results
- [smart_contract] Critical: Manipulation of user roles inside the system via unvetted wallet or smart contract that may result in any critical severity issue
- [smart_contract] Critical: Permanent freezing of funds
- [smart_contract] Critical: Permanent freezing of funds from an unvetted address
- [smart_contract] Critical: Protocol insolvency from an unvetted address
- [smart_contract] High: Manipulation of user roles inside the system via unvetted wallet or smart contract that may result in any high severity issue
- [smart_contract] High: Permanent freezing of unclaimed royalties
- [smart_contract] High: Permanent freezing of unclaimed yield
- [smart_contract] High: Temporary freezing of funds
- [smart_contract] High: Theft of unclaimed royalties
- [smart_contract] High: Theft of unclaimed yield
- [smart_contract] Medium: Griefing (e.g. no profit motive for an attacker, but damage to the users or the protocol)
- [smart_contract] Medium: Theft of gas
- [smart_contract] Medium: Unbounded gas consumption
- [smart_contract] Low: Contract fails to deliver promised returns, but doesn't lose value

## Impact notes

(none)

## Rewards

- [smart_contract] Critical: maxReward=$100,000, minReward=$50,000, rewardCalculationPercentage=10, rewardModel=range
- [smart_contract] High: fixedReward=$5,000, rewardModel=fixed
- [smart_contract] Medium: fixedReward=$2,000, rewardModel=fixed
- [smart_contract] Low: fixedReward=$1,000, rewardModel=fixed

## Reward notes

Rewards are distributed according to the impact the vulnerability could otherwise cause based on the Impacts in Scope table further below.
                                                                                                                
**Reward Calculation for Critical Level Reports**

For critical Smart Contract vulnerabilities, the reward is calculated as 10% of the funds directly affected, subject to a minimum reward of USD 50,000 and a maximum reward of USD 100,000.

Funds at risk are calculated at the time of report submission and are limited to on-chain assets directly exposed by the vulnerability. These include offer proceeds, redemption liquidity, fees, other protocol-controlled vault balances, and the value of any ONyc that could be minted without the corresponding required deposit.

Capital held off-chain by On Re SAC Ltd within the regulated Bermuda SAC is excluded from the funds-at-risk calculation.

**Deployed Contract Requirement**

To be eligible for a reward, the reported vulnerability must be present in the most recently deployed smart contract and must produce an eligible impact against an asset in scope.

Vulnerabilities that exist only in the GitHub source code, but not in the deployed contract, are not eligible for a reward. This may happen where a vulnerability has already been fixed in the deployed artifact or on-chain program before the public source code or related communication has been updated.

For the purpose of reward eligibility, the deployed contract takes precedence over the GitHub source code.

**Repeatable Attack Limitations**

In cases of repeatable attacks for smart contract bugs, only the first attack will be counted, regardless of whether the smart contract is upgradable, pausable, or killable.
                                                                                                                
**Previous Audits**

OnRe has provided these completed audit reports for reference. Any unfixed vulnerability mentioned in these     
reports is not eligible for a reward.                                  
                                                                                                                
**Proof of Concept (PoC) Requirements**                                                                           
                                                                                                                
A PoC is required for the following severity levels:
- Smart Contract, Critical Severity Level
- Smart Contract, High Severity Level
- Smart Contract, Medium Severity Level                                                                         
- Smart Contract, Low Severity Level
                                                                                                                
All PoCs submitted must comply with the Immunefi-wide [PoC Guidelines and Rules.](https://immunefisupport.zendesk.com/hc/en-us/articles/9946217628561-Proof-of-Concept-PoC-Guidelines-and-Rules)

Solana PoCs must be reproducible in a deterministic local environment using tools such as `solana-program-test`, `anchor-bankrun`, or LiteSVM.

Ethereum PoCs must be reproducible in a local testing environment using Foundry, Hardhat, or an equivalent framework, against the relevant deployed contract versions. Researchers should use a local mainnet fork where applicable and specify the fork block number.

Bug report submissions without a PoC when a PoC is required will not be provided with a reward.

**Reward Payment Terms**

Payouts are handled by the OnRe team directly and are denominated in USD. However, payments are done in USDC.

## Out of scope (program-specific)

The following are explicitly out of scope:

- Economic strategies that optimize execution against the Prop AMM's intended pricing mechanism, including transaction splitting, transaction sequencing, wallet distribution, and execution timing.
- Differences in execution prices, effective redemption rates, or aggregate proceeds arising from the intended operation of the pricing curve, liquidity constraints, or configured market parameters.
- Frontends, websites, APIs, backend services, points and rewards systems, and other off-chain infrastructure.
- Vulnerabilities originating exclusively in third-party protocols, external integrations, or third-party smart contracts.
- Testnet, staging, development, and other non-production deployments.
- Off-chain reinsurance operations, underwriting decisions, investment performance, and collateral management.
- Actions performed by authorized privileged accounts within their intended permissions.

These exclusions do not apply to implementation vulnerabilities in an in-scope contract that violate the protocol's intended accounting, pricing, or authorization rules and result in an eligible impact.

## Out of scope and rules

.

## Prohibited activities (program-specific)

(none)

## Known issues (1)

- The update_offer_fee instruction validated the new fee against `MAX_BASIS_POINTS` (10000 bps, 100%) instead of `MAX_ALLOWED_FEE_BPS` (1000 bps, 10%), the constant `make_offer` uses. This let an existing offer be updated to a fee above the protocol's 10% ceiling.

The instruction is gated to the protocol boss, which on mainnet is the Squads V4 multisig at `45YnzauhsBM8CpUz96Djf8UG5vqq2Dua62wuW9H3jaJ5`. No unprivileged path reaches this code. Fee mutability and timing are also covered by acknowledged finding W8 in the public Ackee Blockchain Security audit, and by the documented trust model (Report Revision 1.0, page 19).

The constant has been corrected and the cap now matches `make_offer`. Any submission describing the same constant mismatch or the resulting "fee escalates above 10% via `update_offer_fee`" behavior is a duplicate of this known issue. (https://github.com/onre-finance/onre-sol/commit/b1d24ca734b64d60ac72b06f2b69bd10f8aa4d9f)
