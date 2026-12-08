# Audit Comp | Polyester

- Page: https://immunefi.com/bug-bounty/audit-comp-polyester/scope/
- Max bounty: $25,000
- KYC required: no
- Paused: no
- Invite only: no
- Program type: Smart Contract
- PoC required for: smart_contract - critical, smart_contract - high, smart_contract - medium
- End date: 2026-12-20T23:00:00.000Z

## Assets in scope (6)

- [smart_contract] https://github.com/immunefi-team/audit-comp-polyester/tree/86c7854d74967dd4db5db672eb5b07cf963cd67d/src/active/account — FundingAccount, the uAsset ledger that holds every deposited zToken, with its interfaces
- [smart_contract] https://github.com/immunefi-team/audit-comp-polyester/tree/86c7854d74967dd4db5db672eb5b07cf963cd67d/src/active/bridge — Zipper bridge: ZipperEndpoint (requests, votes, execution, refunds), ZipperFactoryChain, ZipperFactoryKey, ZipperFactoryFee, ZipperFactoryToken, DepositBatchRouter, ValidationBatchRouter. ZipperFactoryVault and ZipperFactorySubVault are out of scope
- [smart_contract] https://github.com/immunefi-team/audit-comp-polyester/tree/86c7854d74967dd4db5db672eb5b07cf963cd67d/src/active/guard — GuardRegistry, guard-signed approvals for FundingAccount allowlist changes, with its interface
- [smart_contract] https://github.com/immunefi-team/audit-comp-polyester/tree/86c7854d74967dd4db5db672eb5b07cf963cd67d/src/active/libs — MathLib and StringLib, as used by the contracts in scope
- [smart_contract] https://github.com/immunefi-team/audit-comp-polyester/tree/86c7854d74967dd4db5db672eb5b07cf963cd67d/src/active/tokens/ZToken.sol — ZToken, the ERC-20 created by ZipperFactoryToken for each source chain and source token. SToken.sol, a local test token, is out of scope
- [smart_contract] https://github.com/immunefi-team/audit-comp-polyester/tree/86c7854d74967dd4db5db672eb5b07cf963cd67d/src/active/utils — RepeatCallGuard, as used by the contracts in scope

## Asset notes

__Assets in scope__

The competition covers 1 repository, frozen at the commit below. Researchers review Immunefi's copy, which is identical to the client's code at that commit.

- **polyester.contracts-core** at commit 86c7854d74967dd4db5db672eb5b07cf963cd67d ([repository](https://github.com/immunefi-team/audit-comp-polyester/tree/86c7854d74967dd4db5db672eb5b07cf963cd67d/src/active)):
  - `src/active/bridge/ZipperEndpoint.sol`: deposit and withdrawal requests, validator votes, execution, payout records, refunds and failures;
  - `src/active/bridge/ZipperFactoryChain.sol`: supported chains, address families and address checks;
  - `src/active/bridge/ZipperFactoryKey.sol`: deposit addresses and the accounts they resolve to, including retirement;
  - `src/active/bridge/ZipperFactoryFee.sol`: flat fees per chain and zToken, fee locking and settlement;
  - `src/active/bridge/ZipperFactoryToken.sol`: zToken creation, minting and burning for requests, and routing of minted zTokens to FundingAccount;
  - `src/active/bridge/DepositBatchRouter.sol`: batched submission of deposit requests by the relayer;
  - `src/active/bridge/ValidationBatchRouter.sol`: relay of validator-signed votes to ZipperEndpoint, callable by anyone;
  - `src/active/tokens/ZToken.sol`: the zToken ERC-20, one per source chain and source token;
  - `src/active/account/FundingAccount.sol`: the uAsset ledger: bridge credits, zToken deposits and withdrawals, internal transfers, withdrawals to chain, delegates and allowlists;
  - `src/active/guard/GuardRegistry.sol`: guard-signed approvals for FundingAccount allowlist changes;
  - the interfaces in `src/active/*/interfaces/`, `src/active/libs/MathLib.sol`, `src/active/libs/StringLib.sol` and `src/active/utils/RepeatCallGuard.sol`, as used by the contracts above.

The code in scope is about 2,236 nSLOC of Solidity in 19 files. `src/active/bridge/ZipperFactoryVault.sol`, `src/active/bridge/ZipperFactorySubVault.sol` and `src/active/tokens/SToken.sol` are in the repository but out of scope.

__Contracts that hold funds__

Only zTokens exist on Polychain. The real assets stay on the external chains, in vaults and in deposit addresses not yet swept to a vault, and no contract in scope controls them.

- `FundingAccount.sol`: every zToken deposited into the ledger, behind the uAsset balances of all accounts (available, and frozen by allowed apps).
- `ZipperEndpoint.sol`: the zTokens of every withdrawal in progress, until they are burned, refunded or sent to the recovery address.
- `ZipperFactoryFee.sol`: withdrawal fees until they are settled, and fees whose payout failed.

Users also hold zTokens in their own wallets.

Every contract except GuardRegistry and the ZTokens sits behind a TransparentUpgradeableProxy; upgrades go through a ProxyAdmin outside the repository. ZipperEndpoint has six pause switches (request deposit, request withdraw, validation, execution, refund deposit, refund withdraw), and FundingAccount has four global switches (deposit, withdraw, withdraw to chain, internal transfer) plus a switch each account sets for its own bridge credits.

__Privileged roles__

The initializers and the GuardRegistry constructor give the deployer `DEFAULT_ADMIN_ROLE` on every contract that has roles, plus `RECOVERY_MANAGER_ROLE`, `EDITOR_ROLE` and `PAUSER_ROLE` on ZipperEndpoint, `EDIT_ROUTE_RECEIVER_ROLE` and `TOKEN_STATUS_ROLE` on ZipperFactoryToken, `RECOVERY_MANAGER_ROLE`, `EDITOR_ROLE` and `FEE_UPDATER_ROLE` on ZipperFactoryFee, `EDITOR_ROLE` on ZipperFactoryChain, DepositBatchRouter and FundingAccount, and `RELAYER_ROLE` on DepositBatchRouter. ValidationBatchRouter has no roles. Every other role starts with no holder and is granted later by `DEFAULT_ADMIN_ROLE`, except ZipperFactoryFee's `ENDPOINT_ROLE`, which `EDITOR_ROLE` sets through `setEndpoint`. ZTokens have no roles: their owner is ZipperFactoryToken.

| Role | Powers | Holder on testnet (stated by Polyester, 5 Dec 2026) |
| :---- | :---- | :---- |
| Proxy admin | Upgrades every contract except GuardRegistry and the ZTokens | One ProxyAdmin for all proxies, owned by the deployer key |
| `DEFAULT_ADMIN_ROLE` (each contract) | Grants and revokes every role in that contract | The deployer key, on every contract that has roles |
| `EDITOR_ROLE` | ZipperEndpoint: the vault registries and repeat-call exemptions. ZipperFactoryChain: chains, address families and address rules. ZipperFactoryFee: fee recipients and the endpoint. DepositBatchRouter: the relayer list. FundingAccount: the global pauses, the GuardRegistry and ZipperEndpoint addresses, zToken and uAsset mappings and flags, allowed apps and repeat-call exemptions | The deployer key |
| `PAUSER_ROLE` | Pauses and unpauses any of ZipperEndpoint's six stages | The deployer key |
| `RECOVERY_MANAGER_ROLE` | Sets the recovery addresses that receive failed withdrawals and their fees, and resolves failed fee payouts | The deployer key |
| `FEE_UPDATER_ROLE` | Sets the flat fee per chain and zToken | The deployer key and one fee updater key |
| `RELAYER_ROLE` | Creates deposit requests on ZipperEndpoint, directly or through DepositBatchRouter | On ZipperEndpoint: DepositBatchRouter, DepositRequestAgent and the deployer key. On DepositBatchRouter: ten relayer keys and the deployer key |
| Validators, `VALIDATOR_MANAGER_ROLE` and `VALIDATION_ROUTER_ROLE` | Validators vote on every request: two thirds of the quorum approve, one third rejects. The manager adds and removes validators and sets the quorum. The router relays votes that validators signed; anyone can submit them | Four validator keys with a quorum threshold of 4 (three approvals approve a request, two rejections reject it). Manager: the deployer key. Router: ValidationBatchRouter |
| `EXECUTOR_ROLE`, `REFUND_DEPOSIT_ROLE` and `REFUND_WITHDRAW_ROLE` | Execute approved requests, record and replace payout hashes, fulfil, reject or fail withdrawals, and record refunds | Five executor keys. Each refund role: one dedicated key and one of the executor keys |
| ZipperFactoryToken roles | `CREATE_TOKEN_ROLE` signs zToken creation; `MINT_TOKEN_ROLE` and `BURN_TOKEN_ROLE` mint and burn zTokens; `TOKEN_OWNERSHIP_ROLE` transfers a ZToken's ownership; `TOKEN_STATUS_ROLE` disables deposits or withdrawals of a zToken; `EDIT_ROUTE_RECEIVER_ROLE` sets where minted zTokens are routed | Creation and route receiver: the deployer key. Status flags: the deployer and one other key. Mint and burn: ZipperEndpoint |
| ZipperFactoryKey roles | `CREATE_KEY_ROLE`, `CHANGE_KEY_ROLE` and `RETIRE_KEY_ROLE` link, change and retire deposit addresses | Creation: the deployer and one scanner key. Changes: the deployer and three other keys. Retirement: two keys |
| ZipperFactoryVault roles (contracts out of scope) | Create vaults, add sub-vaults and change vault records that ZipperEndpoint reads | Vault creation and sub-vault additions: the deployer and one vault key. Vault changes: the deployer key |
| Allowed apps (FundingAccount) | Freeze, unfreeze and withdraw any account's available balance for their allowed uAssets | TradingGateway, added by the FundingAccount editor. The exchange is out of scope |
| Guard signers | Approve allowlist changes and signer rotation for one account | One per account, registered by the account itself; in the Polyester app, a Polyester-managed key for each account |

On testnet there is no multisig and no timelock: every role is held by single keys or by the contracts named above. Polyester states that mainnet will use multisigs and other controls. Reports are judged on the code, not on the testnet key setup: a role holder acting against its purpose, or a leaked key, is out of scope whatever kind of key holds the role.

These roles are wiring between the contracts, not trusted actors: `MINT_TOKEN_ROLE` and `BURN_TOKEN_ROLE` held by ZipperEndpoint, `ENDPOINT_ROLE` on ZipperFactoryFee held by ZipperEndpoint, `MINTER_ROLE` on FundingAccount held by ZipperFactoryToken, `WHITELISTED_AGENT_ROLE` on ZipperEndpoint and `AUTHORIZED_CALLER_ROLE` on GuardRegistry held by FundingAccount, `RELAYER_ROLE` on ZipperEndpoint held by DepositBatchRouter, and `VALIDATION_ROUTER_ROLE` on ZipperEndpoint held by ValidationBatchRouter.

Anyone can request a withdrawal on ZipperEndpoint, relay validator-signed votes through ValidationBatchRouter, use their own FundingAccount (deposit, withdraw, transfer, withdraw to chain, set delegates and allowlists, pause their own bridge credits), set and rotate their guard signer, create a zToken with a valid `CREATE_TOKEN_ROLE` signature, and use the ZToken ERC-20 functions and permit. Delegates act for an account within its allowlists. Harm caused by any caller doing these is in scope.

__Deployment__

The contracts run on Polychain testnet, verified on [Polyester Scan](https://testnet.scan.polyester.com), at the addresses on the [Polyester contracts page](https://testnet.polyester.com/docs/user-docs/reference/polyester-contracts). Researchers may read its state. The testnet may be upgraded during the competition; reports are judged on the code at the competition commit, and a difference on testnet is not a finding. A testnet upgrade does not make an issue a public known issue. Never test against the testnet deployment, the testnet app or any public network: run PoCs on a local Hardhat network.

__Build and test__

```
git clone https://github.com/immunefi-team/audit-comp-polyester.git
cd audit-comp-polyester
git checkout 86c7854d74967dd4db5db672eb5b07cf963cd67d
yarn install
yarn compile
yarn deploy:local   # deploys and links the contracts on the in-process Hardhat network
yarn flow:local     # runs one deposit and one withdrawal and checks the balances
yarn test           # runs test/flow.test.js, the same flow as a Hardhat test from a fresh deployLocal()
```

The build uses Hardhat 2.26.3 and Solidity 0.8.22 with the optimizer at 200 runs. `scripts/deploy_local.js` exports `deployLocal()`, which deploys every contract in scope, including ValidationBatchRouter with `VALIDATION_ROUTER_ROLE`, and returns the accounts, the contracts and the configured values, so a Hardhat test can start from a fresh deployment. The repository ships one example test, `test/flow.test.js`: it starts from `deployLocal()` and runs the deposit and withdrawal of `scripts/flow_local.js`, with deposit votes relayed as signed votes through ValidationBatchRouter and withdrawal votes cast directly with `validateRequest`. The full test suite is kept outside the repository. A PoC is a Hardhat test in `test/` written the same way, run with `yarn test` or `npx hardhat test`. The scripts refuse any network but the in-process Hardhat one. Locally each proxy has its own ProxyAdmin; on testnet the proxies share one.

__Asset Accuracy Assurance__

The code is frozen at the commit above for the whole competition. The in-scope repository will not be updated until the competition ends.

__KYC__

KYC is not required for this competition.

__Insights__

Insights are accepted, under Immunefi's Insight Severity Level article and the Standardized Competition Reward Terms.

__Standardized Rules__

This competition follows Immunefi's standard competition rules. For the full default rules on validity, duplicates, known issues, severity, disputes, KYC, payments and publication, read [How Audit Competitions Work: Rules and Policies](https://immunefisupport.zendesk.com/hc/en-us/articles/48851147752081-How-Audit-Competitions-Work-Rules-and-Policies). Where this program page defines a specific rule, the program page prevails.

## Impacts in scope (18)

- [smart_contract] Critical: A mint larger than the deposited amount minus the locked fee, for example through decimals, precision or amount manipulation
- [smart_contract] Critical: A request approved by distinct current validators numbering less than two thirds of its quorum, through a forged, replayed or double-counted vote
- [smart_contract] Critical: A withdrawal paid above the requested net amount, or to an address other than the one in the request
- [smart_contract] Critical: A withdrawal paid without its zTokens locked and burned, paid more than once, or paid and also refunded
- [smart_contract] Critical: Any path, without special access, that moves funds from a deposit address or vault anywhere other than the bridge vault or the requested destination, excluding return payouts
- [smart_contract] Critical: More than one mint for one deposit request: one request minted or credited more than once, an identical request accepted twice, or one request both refunded and minted
- [smart_contract] Critical: Permanent freezing of funds
- [smart_contract] Critical: Theft of zTokens from a user's wallet or from a contract in scope, through a bug in a contract in scope, by a caller without a role
- [smart_contract] Critical: uAsset balances in FundingAccount created or increased without matching zTokens, spent more than once, or spent from another account by an address that is neither that account nor its delegate
- [smart_contract] Critical: zTokens minted without a matching, finalized deposit to the deposit address: a fake, failed, reverted or unconfirmed transaction, or a crafted or forged payload
- [smart_contract] High: A crafted request or transaction that causes another user's valid deposit or withdrawal to be lost or credited elsewhere
- [smart_contract] High: A deposit credited to a Polychain account other than the deposit address's owner
- [smart_contract] High: A mint smaller than the deposited amount minus the locked fee, a burn larger than the request's net amount, or a payout below the requested net amount, caused by amount, decimals or payload handling
- [smart_contract] High: A request rejected by distinct current validators numbering less than one third of its quorum, through a forged, replayed or double-counted vote
- [smart_contract] High: A withdrawal to chain or internal transfer to a destination outside a required allowlist, or an allowlist change accepted without a valid guard approval for that account and action (forged, replayed or expired)
- [smart_contract] High: One withdrawal burning or debiting the user's zTokens more than once
- [smart_contract] Medium: A bypass of the deposit or withdrawal minimum or the locked fee, so that the bridge credits or pays more than its terms
- [smart_contract] Medium: One crafted request or source transaction, without special access, that stops deposit or withdrawal processing for other users on a chain until manual intervention

## Impact notes

__Proof of Concept (PoC) Requirements__

A runnable PoC is required for every report that claims a Critical, High or Medium impact. Insights follow Immunefi's Insight Severity Level article and need no runnable PoC.

- PoCs are Hardhat tests on the local Hardhat network, on the unmodified Solidity code and scripts at the competition commit; adding test files under `test/`, new Solidity files that only the PoC deploys (attacker contracts, mock tokens, mock apps or accounts) in a new folder inside the compiled sources, such as `src/active/poc/`, and the dev dependencies named below is not a modification. No file present at the competition commit may change, apart from the package.json and lockfile entries that `yarn add --dev` writes for the dev dependencies named below. Start from `deployLocal()` in `scripts/deploy_local.js`, which deploys, links and configures the contracts. A PoC may add its own test setup on top of it, such as more chains, tokens, accounts or validators, as long as the configuration is one the privileged roles could legitimately set. A configuration is legitimate when `deployLocal()` sets it, when the testnet deployment uses it, or when nothing in the code, the documentation or this page at the competition commit excludes it. Mapping in FundingAccount a token that ZipperFactoryToken did not create, or undoing a link between contracts that `deployLocal()` sets, is not a legitimate configuration.
- In the local deployment, Hardhat test accounts take the relayer, validator and executor steps directly. Validator votes can be cast with `validateRequest` or relayed as signed votes through ValidationBatchRouter. In a PoC these roles act honestly: the relayer submits only requests that each describe one real, confirmed deposit, with its true amount, token, address and source transaction (resubmitting the same deposit is honest, see Intended behaviour 1); validators approve a deposit request that matches a real deposit and any withdrawal request the contracts created, relying on the contracts for the lock, and reject a request only for a stated off-chain reason (for example a deposit no longer confirmed, a deposit submitted again, or a withdrawal that compliance screening refused); validators approve at most one request for each real deposit, in its canonical encoding, and the executor mints each source transfer at most once; the executor and refund roles record exactly what happened. The PoC states what deposit or payout each request stands for. A PoC may not rely on a role holder misbehaving or on an off-chain check failing, with three exceptions. A test contract registered as an allowed app for one uAsset may try to reach another (Polyester-specific out of scope, item 4). The executor or a refund role may make a further call on a request it already settled, only to show that the contracts accept a call they should refuse: for example one deposit request minted or credited twice, or both refunded and minted, or one withdrawal both paid and refunded. The relayer may send the same deposit request a second time, to show that the contracts accept an identical request twice; showing the second acceptance is enough.
- `test/flow.test.js` is the example layout: a Hardhat test that starts from a fresh `deployLocal()` and runs the deposit and withdrawal of `scripts/flow_local.js`, with the test accounts acting as relayer, validators and executor. PoCs placed in `test/` the same way run at the competition commit with `yarn test`.
- The repository does not include chai or @nomicfoundation/hardhat-network-helpers, and neither is needed. A PoC that uses them says so and installs them as dev dependencies: `yarn add --dev chai@4 @nomicfoundation/hardhat-network-helpers@1`.
- Never test on the Polychain testnet deployment, the testnet app, a public testnet or mainnet.

__Notes on the impacts__

Seventeen impacts are specific to this bridge and are listed as custom impacts; Permanent freezing of funds is Immunefi's standard impact. There is no Low impact in this competition. The notes below say how the impacts apply. Where a note and the short text of an impact differ, the note prevails.

- **Trusted backend.** The Zipper backend (relayer, validators, executor and their off-chain checks) is out of scope and trusted. An impact counts only when a bug in the contracts in scope causes it with the roles acting honestly, or through one of the three exceptions in the Proof of Concept Requirements, for example an identical request the contracts accept twice, or a balance FundingAccount credits without matching zTokens.
- **Validator votes.** A vote that ValidationBatchRouter or ZipperEndpoint counts without a valid signature or call from a current validator, or counts more than once for the same validator and request, is a bug. Approval needs approving votes from at least two thirds of the request's quorum, and rejection needs rejecting votes from at least one third: with the testnet quorum of 4, three approvals and two rejections. A rejection by two of four validators is intended. Such a bug is Critical when it lets a request reach approval with approving votes from fewer distinct current validators than that, and High when it lets a request reach rejection with rejecting votes from fewer. A current validator is an address that is a validator when its vote is counted, and a request's quorum is the threshold stored when the request was created. Showing the vote count is enough: the PoC does not need a false request, and its absence is not a feasibility limitation.
- **More than one mint for one deposit request.** This Critical impact applies to one request minted or credited more than once, an identical request accepted twice, or one deposit request that is both refunded and minted. Two requests for the same source transfer that are not identical follow Intended behaviour 1, whichever impact is claimed. A deposit refund applies only to a request the validators rejected and that was not executed, and minting needs an approved request. The refund call only records the outcome: the payout on the source chain is off chain and out of scope.
- **Locked fee and minimum.** A mint or payout that is too large only because the locked fee was skipped or reduced is the Medium impact on the minimum and the locked fee, not a Critical. The only minimum on chain is an amount above the locked fee; the app's own minimums are enforced off chain and are out of scope.
- **External-chain funds.** External-chain custody is out of scope. The Critical impact on moving funds from a deposit address or vault applies when a bug makes the contracts in scope record a request or payout that an honest executor would follow to the wrong destination.
- **Deposits credited to another account.** A deposit credited on Polychain to an account other than the deposit address's owner is High. The wallet fallback of Intended behaviour 10 is not a wrong credit.
- **Theft of zTokens.** The Critical impact on theft applies only when no other impact or note describes the way the zTokens were taken. A transfer or withdrawal by an account or its delegate outside a required allowlist, or after an allowlist change without a valid guard approval, is High, and a locked fee that is skipped or reduced is Medium, even when the attacker ends up with the zTokens.
- **uAsset balances.** An allowed app acting within its allowed uAssets is intended (Intended behaviour 17). An allowed app that can reach a uAsset it is not allowed to use is the Critical impact on uAsset balances. One withdrawal that debits its user twice is High, even when the extra zTokens stay in a contract in scope.
- **Guard approvals.** The High impact on allowlist changes also covers a guard signer rotation accepted without a valid approval from the current signer. Allowlists and the guard protect an account even from whoever controls its key or acts as its delegate, so a PoC may make the call from the account itself or from a delegate. This is neither harm to the attacker's own account nor an unlikely condition, and showing the change, rotation or transfer accepted is enough.
- **Lost deposits and withdrawals.** A deposit or withdrawal is lost when it is never credited or paid and no role holder can complete, refund or fail it on chain. A proxy upgrade or any other code change does not count as a way to do so. If a role holder still can, it is the Medium impact on stopped processing, which also covers locking one other user's funds. A withdrawal paid to another address is Critical. A deposit or withdrawal that no role holder can complete, refund or fail while a contract in scope still holds its zTokens is Permanent freezing of funds (Critical), not a lost deposit or withdrawal.
- **Permanent freezing.** Funds held by a contract in scope are permanently frozen when no function of the contracts in scope, called by any role holder, can release them to their owner or to the recovery address. A proxy upgrade or any other code change does not count as a way to release them. Funds that were burned or never minted are not frozen: they are judged as lost. zTokens that users send to a contract by mistake with a plain ERC-20 transfer are not covered. "Manual intervention" in the Medium impact means an action by one of the roles listed under Privileged roles that is not part of normal processing, such as pausing, changing a setting, or refunding or failing a request that should have been completed. Sending a reverted call or batch again, or its items separately, is normal processing, unless the attacker can keep every new attempt from succeeding.

__Intended behaviour__

The following are intended and are not bugs:

1. Submitting the same source transaction again, or with its address, tag, transaction hash or index in another encoding the contracts accept, can create a new request ID. The contracts do not link requests for the same source transfer; the validators approve only the canonical encoding and the executor mints each source transfer at most once. On chain, it is a finding only if the contracts accept the same request for the same resolved account twice, or credit that account more than once for one request.
2. Deposit requests are sent on chain by the relayer. The contracts do not verify user signatures.
3. Each request keeps the fee locked when it was created; later fee changes do not reprice it. The withdrawal fee is not refunded when a withdrawal is refunded.
4. A refunded withdrawal sends zTokens to the requesting account's wallet; it does not restore an internal FundingAccount balance.
5. A failed withdrawal sends the net zTokens to the bridge recovery address, and its fee to the fee recovery address. This is not a user refund.
6. Deposits below the minimum or in unsupported tokens are not minted. On chain the only minimum is an amount above the locked fee.
7. XRP addresses with different destination tags are separate deposit identities. On any chain, an address with and without a `:tag` suffix are different identities.
8. A mint does not mean the deposit address has been swept to a vault; a balance remaining on a deposit address is expected.
9. Withdrawals wait when the destination vault does not have enough liquidity.
10. Any revert or rejection of the FundingAccount credit mints the zTokens to the user's wallet instead: a global or user pause, a zToken that is not enabled, has deposits off or is not mapped to a uAsset, or a uAsset with deposits off. A failed forward to an app leaves the credit in FundingAccount.
11. An approved deposit cannot be refunded or rejected.
12. A request keeps the account its deposit address resolved to when it was created, even if the address is later changed or retired.
13. The disable flags in ZipperFactoryToken and ZipperFactoryChain apply only when a request is created. FundingAccount's own zToken and uAsset deposit flags are checked when an approved deposit is credited, so they send deposits in flight to the user's wallet; its withdraw flags are checked when the user withdraws.
14. A uAsset can be withdrawn as any zToken mapped to it while that zToken's pool has a balance, so a withdrawal can draw on liquidity bridged from another chain.
15. Every zToken has 18 decimals; source amounts are converted off chain.
16. One destination-chain transaction can pay several withdrawals, and the executor can replace a committed payout hash (for example to bump the fee) until the withdrawal is fulfilled.
17. Allowed apps can freeze, unfreeze and withdraw any account's available balance for their allowed uAssets, without that account's approval.
18. Delegates can withdraw to a destination chain address they choose and transfer to any account, within the account's allowlists, without a guard approval.
19. Each account sets its first guard signer once with `initializeSigner` and can replace it only with `rotateSigner`, approved by the current signer. On chain the signer can be any nonzero address except the account itself. Switching an allowlist requirement on needs no approval.
20. Some calls are limited to one per caller per block (RepeatCallGuard): `reqWithdrawZToken`, and FundingAccount's `deposit` and `withdraw`.
21. A withdrawal whose destination exactly matches a retired deposit address, on any chain, is refused.
22. Users can hold zTokens in their own wallets (after a routing fallback, a local withdrawal or a refund); these are not uAsset balances until deposited into FundingAccount.
23. Anyone can relay validator-signed votes through ValidationBatchRouter until the vote's deadline. A vote counts once per validator and request. ZipperEndpoint skips a relayed vote while validation is paused, for a request that is no longer pending, from an address that is not a current validator, from a validator who already voted, or whose reason code does not match the decision; with `requireSuccess` off, skipped votes are reported in the returned bitmap, and with it on, the first skipped vote reverts the batch.

__Trust assumptions__

- In scope: a request or call the contracts accept but should refuse, made without any role; harm that a bug in the contracts causes while the roles act honestly; a further call by the executor, a refund role or the relayer that the Proof of Concept Requirements allow, when the contracts accept it but should refuse it; and an allowed app reaching a uAsset it is not allowed to use.
- The relayer, the validators and the executor and refund roles are trusted to submit, approve, record and settle requests correctly. Reports that need them to submit false or altered requests, sign or cast a vote for a false request, or record wrong payouts, failures or refunds are out of scope, except for the further calls that the Proof of Concept Requirements allow. Resubmitting a real deposit is honest (Intended behaviour 1). ValidationBatchRouter itself is code in scope: its signature and deadline checks, and ZipperEndpoint's handling of the votes it relays, are judged like any other contract.
- Guard signers are trusted for allowlist changes and signer rotation, and a leaked guard key is out of scope.
- The operators' configuration (fees, chains, address rules, tokens, routes and allowed apps) is a trusted action within what the code allows. A legitimate configuration that triggers a bug harming users stays in scope.
- External-chain custody (vaults, deposit addresses, sweeps and Cubist signing), compliance screening, the off-chain backend and the testnet app are outside the contracts and trusted.
- The role holders listed under Privileged roles are trusted for the actions described there, whatever kind of key or contract holds the role on testnet.

__Public Disclosure of Known Issues__

Bug reports on public known issues are not eligible for a reward. Public known issues are only:

- issues publicly disclosed in the in-scope repository before the competition starts;
- limitations that a code comment at the competition commit names as accepted or intentionally unhandled, together with the behaviour it accepts. A to-do or fix-me note, or a general warning, is not a known issue;
- issues that Polyester publishes during the competition in the Known Issues section of this page, for reports submitted after the publication (see Private Known Issues Reward Policy).

Findings of the previous reviews are not public known issues by themselves. A report on a root cause already found in the previous reviews is valid only if the fix is incomplete, missing at the competition commit, or introduces a new bug.

Reports that one fix resolves share one root cause and count as one finding, rated at the highest impact shown. This applies to every report, not only to root causes from the previous reviews, and sits alongside Immunefi's duplicate rules.

__Known Issues__

Polyester lists no known issue for this competition. Every finding of the previous reviews is resolved at the competition commit. Only the categories under Public Disclosure of Known Issues are public known issues; anything else Polyester knew before a report is a private known issue, paid at full severity.

__Documentation and code__

Where the documentation and the code at the competition commit differ, the code is the reference. Some public documents describe Zipper validators as permissionless, ZipperFactoryVault and ZipperFactorySubVault as published only so the code compiles, and every contract except GuardRegistry as a proxy, although ZTokens are not proxies. Reports that only restate out-of-date documents are not eligible.

__Coverage__

No previous review covered FundingAccount, GuardRegistry, ZToken, DepositBatchRouter or ValidationBatchRouter. They are fully in scope. Every contract in scope, reviewed before or not, is judged at full severity.

__Previous Reviews__

- Trail of Bits, Fabric Labs Zipper Protocol, April 2025 (3 Informational, all resolved): [report](https://github.com/trailofbits/publications/blob/master/reviews/2025-05-fabriclabs-zipperprotocol-securityreview.pdf)
- Pashov Audit Group, Zipper, May 2025 (7 Low, all resolved): [report](https://github.com/pashov/audits/blob/master/team/pdf/Zipper-security-review_2025-05-05.pdf)

Both reviews covered an earlier version of the bridge contracts in a private repository.

__Private Known Issues Reward Policy__

Private known issues, meaning known issues that were not publicly disclosed, are valid for a reward at their full severity and unlock the reward pool, with no downgrade for being known. Feasibility Limitations apply to them as to any report. Public known issues are invalid. Whether an issue was public is judged as of the time the report is submitted: a private known issue that Polyester publishes during the competition in the Known Issues section of this page becomes a public known issue only for reports submitted after the publication.

__Feasibility Limitations__

Impact is assessed on the logic of the code at the competition commit, under the most impactful conditions the design plausibly allows. Severity can be lowered by one level when the attack needs unlikely conditions or costs more than it gains, or when the loss is bounded to a negligible amount. For an attack that freezes, loses, rejects or stops other users' funds or requests without taking them, the attacker's cost is compared with the value of the funds it affects, not with the attacker's gain. A configuration that is legitimate under Proof of Concept Requirements is not an unlikely condition, and neither is a condition this page describes as the basis of an impact, such as an allowed app reaching for a uAsset it is not allowed to use. Unlikely conditions are events that the attacker cannot bring about from a legitimate configuration and that ordinary use of the bridge does not regularly produce, such as a particular ordering of other users' transactions or a state the honest roles would rarely create. Another user's ordinary deposit, withdrawal or transfer, and the honest roles processing it, are not unlikely conditions. A Medium that is lowered becomes an Insight. Negligible means that the total loss, adding up every repetition that is worth its cost, stays at or below the locked fee of one request or a few base units (wei) of a zToken, whichever is larger. A locked fee that can be skipped again on other requests is not negligible. Harm only to the attacker's own funds or accounts is not valid. Test assets have no value: cost, gain and loss are judged by the effect the same behaviour would have with real funds of the kinds the bridge supports, and Polyester shows the figures it relies on.

## Rewards

- [smart_contract] Critical: level=critical, payout=Portion of the Reward Pool, pocRequired=False
- [smart_contract] High: level=high, payout=Portion of the Reward Pool, pocRequired=False
- [smart_contract] Medium: level=medium, payout=Portion of the Reward Pool, pocRequired=False

## Reward notes

Rewards are distributed among SRs according to Immunefi’s Standardized Competition Reward Terms and include the All Star Pool and Podium Pool reserved for All Star Program participants.

Rewards are denominated in USD and distributed in USDC on Ethereum.

The total reward pool is USD 25,000. It unlocks in full if at least one valid bug is found. If no valid bug is found, 15% of the pool (USD 3,750) unlocks and is distributed under the Insight Rewards Formula.

Private known issues, meaning known issues that were not publicly disclosed, are valid and unlock the reward pool.

A private known issue that Polyester publishes during the competition in the Known Issues section of this page becomes a public known issue for reports submitted after the publication, as set out in the Private Known Issues Reward Policy on this page. Reports submitted before the disclosure keep their validity.

Immunefi will administer researcher payouts from the prepaid reward pool. After the competition has concluded and the final bug reports have been resolved, rewards are distributed all at once based on Immunefi’s distribution formula.

## Out of scope (program-specific)

__Polyester-specific out of scope__

1. Everything in the repository outside the assets in scope: `scripts/`, `test/`, the build configuration, `src/active/tokens/SToken.sol` (a test token for the local scripts) and OpenZeppelin's library code installed by yarn.
2. ZipperFactoryVault and ZipperFactorySubVault, and reports that depend on what they hold. How ZipperEndpoint queries them is in scope.
3. The other Polychain contracts that are not in polyester.contracts-core: DepositRequestAgent, ZipperReturnAddressRegistry, AccountDelegateRouter, InternalTransferFlare, TradingGateway, and the Safe and ERC-4337 contracts. The roles they hold on the contracts in scope are trusted.
4. The exchange: the trading engine (PolyEngine), the trading ledger and its APIs, TradingGateway and any IUAssetReceiver implementation, and reports that need an allowed app to misbehave within its allowed uAssets. FundingAccount's shared balance and withdrawal code stays in scope, including its check that an allowed app touches only its allowed uAssets: a PoC may register a test contract as an allowed app for one uAsset and show it reaching another (Critical impact on uAsset balances).
5. The off-chain Zipper backend (relayer, validators, executor and indexers) and the testnet app, including their deposit and withdrawal decisions.
6. The relayer submitting false or altered deposit requests; validators signing or casting a vote for a false request; the executor or refund roles recording wrong payouts, failures or refunds, except for the further calls that the Proof of Concept Requirements allow. Resubmitting a real deposit is not a false request (Intended behaviour 1): a second mint for it counts only through a contract bug that mints or credits one request twice, or accepts an identical request twice. ValidationBatchRouter's own checks on the votes it relays are in scope.
7. A guard signer approving an allowlist change or a signer rotation, or a leaked guard key.
8. External-chain vaults, deposit addresses, sweeps and Cubist CubeSigner signing.
9. Compliance screening: results, bypasses and delays.
10. Deposit returns and orphan returns, including return payouts and ZipperReturnAddressRegistry. ZipperEndpoint's own deposit refund code is in scope: one deposit request that is both refunded and minted is a valid finding.
11. Attacks on chains and nodes: double spends, reorganizations, consensus and RPC nodes, on Polychain or any source chain.
12. Expected waiting: confirmations, destination-vault liquidity, and indexer, RPC or explorer lag.
13. Faults of testnet chains and tools: reorganizations, chain halts, faucets, test token contracts, third-party wallets, and RPC or explorer outages.
14. Contract findings without effect on deposits, withdrawals, zToken balances or uAsset balances: gas, best practice, events and upgradeability. These are not valid at Critical, High or Medium; they may be submitted as Insights only where Immunefi's Insight Severity Level article allows.
15. Bugs in OpenZeppelin 5.1.0 itself. How the contracts use it is in scope.
16. Reports that only restate public documents that differ from the code at the competition commit.

## Out of scope and rules

To be determined

## Prohibited activities (program-specific)

Testing on the Polychain testnet deployment, the testnet app or any other public testnet or mainnet is prohibited. Run PoCs on a local Hardhat network, starting from the repository's deployLocal() script.

## Known issues (0)

(none)
