# Zama

- Page: https://immunefi.com/bug-bounty/zama/scope/
- Max bounty: $250,000
- KYC required: yes
- Paused: no
- Invite only: no
- Program type: Smart Contract
- PoC required for: smart_contract - critical, smart_contract - high, smart_contract - medium, smart_contract - low
- End date: (none)

## Assets in scope (9)

- [smart_contract] https://etherscan.io/address/0x3b4da65e45Fda2CAa0285A735ab4361a44F171E2 — HCULimit
- [smart_contract] https://etherscan.io/address/0x77627828a55156b04Ac0DC0eb30467f1a552BB03 — KMSVerifier
- [smart_contract] https://etherscan.io/address/0xCe0FC2e05CFff1B719EFF7169f7D80Af770c8EA2 — InputVerifier
- [smart_contract] https://etherscan.io/address/0xD8236B57394f90726b26aB25D38CeAC776E1a7C4 — ProtocolConfig
- [smart_contract] https://etherscan.io/address/0xD82385dADa1ae3E969447f20A3164F6213100e75 — FHEVMExecutor
- [smart_contract] https://etherscan.io/address/0xbBfE1680b4a63ED05f7F80CE330BED7C992A586C — PauserSet
- [smart_contract] https://etherscan.io/address/0xcA2E8f1F656CD25C01F05d0b243Ab1ecd4a8ffb6 — ACL
- [smart_contract] https://etherscan.io/address/0xeb5015fF021DB115aCe010f23F55C2591059bBA0 — ConfidentialTokenWrappersRegistry and the confidential tokens it returns as valid
- [smart_contract] https://etherscan.io/address/0xf102cC9A9D2174630c394f5b7B7D63104E348daa — KMSGeneration

## Asset notes

In scope is the implementation each listed host contract proxy and the registry point to at the block of the report's submission. Confidential token wrappers are in scope only on the implementations listed below. PauserSet is not a proxy: its code at the listed address is in scope. The Codebase section links the source of the implementations deployed when this page was last updated. If they differ from what is deployed, the verified code at the listed address, or for a proxy at the implementation it points to, governs. Zama updates the links after each upgrade. Code that is not deployed at the listed addresses, or in the confidential tokens in scope, is out of scope. Reports quote the implementation address they tested.

Confidential token wrappers are not listed one by one as assets. A confidential token is in scope when, at the block of the report's submission, it is registered and valid in the ConfidentialTokenWrappersRegistry (0xeb5015fF021DB115aCe010f23F55C2591059bBA0), so isConfidentialTokenValid returns true for it, and its proxy points to one of these implementations: 0x2ABad2203Eba104b52cf040cCcFA100Df15687F8, 0x35E980f5Fe42BBA64C1ed0332AADACb98faBDDaD, 0xc5fe47d6c6fed00b8407a97c3b76e6758586ecea or 0x84b425c6a3089c5f47b62c85f2ecdc48de1751b8. A token upgraded to any other implementation is out of scope until a program update adds that implementation's address to this list; updating the Codebase links does not add it. Tokens the registry has revoked are out of scope. To report a bug in a confidential token, select the registry as the asset and give the token's address in the report. Tokens on the ConfidentialHooklessWrapper implementation (0x84b425c6a3089c5f47b62c85f2ecdc48de1751b8) are in scope on the same terms; cnOPAL (0xBf8E1DBD6564dccCCB81A23438a92794E129ECFf) is one of them.

Only the Ethereum mainnet deployments listed as assets, and the confidential tokens in scope through the registry as set out above, are in scope. Deployments on other chains and on testnets are out of scope.

OpenZeppelin runs a separate bug bounty for its libraries, including OpenZeppelin Confidential Contracts: https://immunefi.com/bug-bounty/openzeppelin. The libraries themselves are out of scope for this program. Library code that runs in a contract in scope, such as the ERC-7984 token and wrapper logic in the confidential token wrappers, is in scope, because Zama fixes and upgrades its own deployments. A vulnerability that OpenZeppelin disclosed in a security advisory before the report was submitted is a known issue.

## Impacts in scope (22)

- [smart_contract] Critical: A forged encrypted input, or one used by another user, contract or chain, accepted by verifyInput without a valid coprocessor signer threshold
- [smart_contract] Critical: A forged or tampered decryption result accepted by verifyDecryptionEIP712KMSSignatures with fewer valid signatures than the threshold of the KMS context the proof names
- [smart_contract] Critical: An in-scope contract bug that makes honest coprocessors compute, or the protocol accept, a result different from the specified FHE operation
- [smart_contract] Critical: Any change to KMS or coprocessor signer sets, thresholds, contexts or epochs made without the Protocol DAO or the required signer quorum
- [smart_contract] Critical: Direct theft or permanent freezing of funds held in a confidential token wrapper in scope, with USD 250,000 or more at risk
- [smart_contract] Critical: Permanently bricking the protocol so no decryption, input verification or key/context rotation can succeed again. The root cause must be in a listed contract; a bug in how an application integrates with FHEVM is out of scope, even if it locks that application's funds. Permanent means it can't be undone without an upgrade of a contract in scope
- [smart_contract] Critical: Registering a key or CRS digest that the KMS quorum didn't produce, or completing or aborting keygen/crsgen without authorization
- [smart_contract] Critical: Unauthorized decryption or disclosure of a confidential value: getting an off-chain decryption of a handle the attacker has no right to, through public decryption, user decryption or delegation
- [smart_contract] Critical: Unauthorized upgrade, re-initialization or takeover of a proxy or of ACL ownership
- [smart_contract] Critical: Using a ciphertext handle the attacker has no right to in FHE computation
- [smart_contract] High: Bypassing pause: allow or compute while the ACL is paused, or an unauthorized pause or unpause
- [smart_contract] High: Bypassing the HCU per-tx, per-depth or per-block limits
- [smart_contract] High: Bypassing the deny list: a denied account successfully calls allow, allowForDecryption or allowTransient
- [smart_contract] High: Direct theft or permanent freezing of funds held in a confidential token wrapper in scope, with USD 20,000 to 249,999 at risk
- [smart_contract] High: Signatures from a destroyed KMS context still being accepted
- [smart_contract] High: Temporary freezing of funds held in a confidential token wrapper in scope, or a protocol-wide DoS of decryption or input verification, lasting 24 hours or more, caused by a logic bug that keeps it down with no further spending by the attacker and that ends without a contract upgrade. An authorized pause is not a DoS
- [smart_contract] High: Transient permissions leaking across transactions or callers
- [smart_contract] High: Using a user-decryption delegation after it expired or was revoked, or bypassing invalidateDecryptionSignaturesBefore
- [smart_contract] Medium: Direct theft or permanent freezing of funds held in a confidential token wrapper in scope, with less than USD 20,000 at risk
- [smart_contract] Medium: Making the FHEVM contracts emit FHE operations that were not accounted for by HCULimit without being allowlisted to do so
- [smart_contract] Low: A contract fails to deliver what it promises (wrong revert, wrong view output, wrong event payload) without losing value or breaking confidentiality
- [smart_contract] Low: Unbounded gas consumption

## Impact notes

__Definitions__

- A permission is any access the ACL records for a handle: persistent, transient, delegated, or public decryption.
- Protocol-wide means every application using the Ethereum deployment is affected, not one application or one user.
- Permanent means it can't be undone without an upgrade of a contract in scope.
- A handle the attacker has no right to is one the ACL never granted them, or one the ACL granted them only because of a bug in a contract in scope, for example a confidential token wrapper that grants the attacker access to another user's balance.
- Impacts are assessed on the contracts deployed at the listed addresses and on the confidential token wrappers in scope through the registry. Functions that are not in the deployed code are out of scope.

__Proof of concept__

1. Every report needs a runnable PoC. Reports without one are closed.
2. Run the PoC locally, never on mainnet, a public testnet, or against the live KMS or relayer. Use a fork of Ethereum mainnet, or Zama's Foundry setup (https://github.com/zama-ai/forge-fhevm), which mocks the coprocessors and the KMS. On a fork of Ethereum mainnet, the PoC runs the deployed contracts and prints the version of each host contract it uses (getVersion). If the Foundry setup ships host contract versions other than those deployed, older or newer, a PoC built on it prints the versions it runs and shows that the code it exercises is the same in the version deployed at the listed address. A PoC that deploys wrapper or registry code into it shows that it is the code of the implementation the affected proxy points to.
3. A fork has no KMS nodes or coprocessors, so nothing on it can produce their signatures. When a PoC on a fork needs them, its test setup may swap the deployed signer keys for mock keys that stand in for the honest nodes. On a fork this is done by impersonating the ACL owner (0xb6d69d5f334d8b97b194617b53c6ab62f8681ef3), which the host contracts check for signer changes. The setup changes only the keys and keeps the deployed number of signers and threshold. The mock keys sign only what honest nodes would, except for up to one fewer than the threshold of them when the attack relies on malicious nodes. This setup reproduces what the honest network does on mainnet and is not part of the attack. It is the only use of a privileged role a PoC may make: a report in which any step of the attack uses the ACL owner, the Protocol DAO, a pauser or any other privileged role is out of scope.
4. When the impact completes off-chain, show on-chain the state or event an honest off-chain component would act on. For example, the ACL records a permission it should not grant, or verifyDecryptionEIP712KMSSignatures accepts fewer valid signatures than the threshold.
5. For decryption impacts on a fork of Ethereum mainnet, show the on-chain state or event an honest KMS acts on, as the documentation describes it, for example the ACL recording a permission for the attacker on a handle they have no right to. With the Foundry setup, also show that the value the attacker recovers equals the protected value.
6. Mock KMS and coprocessor keys are fine for verification bugs: the PoC must show that the contract accepts what it should reject.

__Known issues and audits__
Reports of known issues are not eligible for a reward. An issue is known if Zama knew about it before the report was submitted and can show it, including when a fix exists but is not deployed yet:
- it is listed in the Known Issues section of this page;
- it is a finding in an audit report published at https://github.com/zama-ai/security-audits for a contract in scope;
- OpenZeppelin disclosed it in a security advisory (for example https://github.com/OpenZeppelin/openzeppelin-confidential-contracts/security/advisories); or
- Zama documented it privately.

Zama may keep known issues private for disclosure reasons. When Zama closes a report as a private known issue, it shares with Immunefi a dated record from before the report that shows the exploit and its impact were understood, such as an internal ticket, a pull request, an email or a chat message. Immunefi verifies it. A researcher who disagrees with the closure can request mediation.

A report that shows the exploit still works against a fix that is already deployed at the listed addresses is not a known issue.

## Rewards

- [smart_contract] Critical: maxReward=$250,000, minReward=$25,000, rewardCalculationPercentage=10, rewardModel=range
- [smart_contract] High: maxReward=$25,000, minReward=$2,000, rewardModel=range
- [smart_contract] Medium: fixedReward=$2,000, maxReward=$2,000, minReward=$1,000, rewardModel=fixed
- [smart_contract] Low: fixedReward=$1,000, rewardModel=fixed

## Reward notes

__Rewards by scenario__

| Scenario | Impacts | Reward (USD) | With a precondition (USD) |
|---|---|---|---|
| Decrypt, or compute on, a value the attacker has no right to | Unauthorized decryption; use of a handle without permission | 250,000 | 100,000 |
| Forged decryption result or input accepted, wrong computation result, change of signers or keys, or contract takeover | Forged decryption result; forged input; signer, threshold, context or epoch change; key or CRS registration; proxy or ACL takeover; wrong FHE result | 250,000 | 100,000 |
| Brick the protocol permanently (only an upgrade restores it) | Permanent bricking | 50,000 | 25,000 |
| Protocol-wide DoS, or temporary freezing of funds held in a wrapper in scope, of 24 hours or more that ends without an upgrade | Protocol-wide DoS or temporary freezing (High) | 10,000 | 5,000 |
| Any other High impact with no funds at risk | Other High impacts | 25,000 | 10,000 |

The "Reward" column applies when the attack needs nothing from the victim beyond normal use, as defined below. The "With a precondition" column applies when the attack also needs an uncommon but legitimate action by the victim, a delegation or permission the victim would not grant in normal use, a protocol state that only follows a routine or expected admin operation (for example, collecting fees), or up to one fewer than the threshold of KMS nodes or coprocessors acting maliciously. Attacks that need the threshold or more are out of scope. The same conditions apply to funds impacts: with a precondition, a funds impact pays 10% of the funds directly affected, up to USD 100,000 for Critical and USD 10,000 for High.

Rewards follow the impact that a runnable PoC demonstrates, using the reward table and the scenario table. Impacts that put funds at risk pay 10% of the funds directly affected, within the range of their severity. The Critical Reward Calculation shown with the reward table (10% of the funds directly affected, from USD 25,000 to USD 250,000) applies only to these funds impacts, and with the limits set in this section: up to USD 100,000 with a precondition, and the permanent bricking row for permanent freezing whose root cause is in a host contract. Every other Critical impact pays the scenario table amount. The amount at risk sets the severity of a funds impact, as shown in the impacts table: USD 250,000 or more for Critical, USD 20,000 to 249,999 for High, and less than USD 20,000 for Medium. A Medium funds impact pays the flat Medium reward. This applies only to loss-of-funds impacts. Funds at risk are the funds the PoC shows can be stolen or permanently frozen. They are counted in underlying tokens at the block of the report's submission and valued in USD at that time using the CoinGecko price of the underlying token; an underlying token with no CoinGecko price, such as a vault share, is valued at the assets it redeems for at that block. Balances are encrypted, so funds at risk are counted from public data at that block. When one run of the attack can reach every holder's balance, they are all the underlying tokens the wrapper holds. Otherwise they are the underlying tokens that public data ties to the holders one run reaches (what they wrapped minus what they unwrapped, or the amount of a pending unwrap), up to all the underlying tokens the wrapper holds. Amounts moved in a local setup, such as the Foundry setup, show how the attack works and do not set the funds at risk. The funds directly affected, in this section and in the Critical reward calculation, are the funds at risk. When one bug reaches several wrappers, for example because they share an implementation, their funds at risk are added up. Repeats of the same attack follow the repeatable-attack rule: the first attack counts in full, and each repeat within 24 hours of the previous one counts with a 50% reduction (the second at 50%, the third at 25%, and so on). Repeats more than 24 hours apart count in full. An attack that reaches one holder per run is a repeated attack: each run counts the funds of the holder it reaches, under this rule. Moving another user's confidential balance counts as theft of funds held in the wrapper. Theft of funds held in a wrapper, and permanent freezing of those funds caused by a bug in a wrapper or the registry, are paid only as funds impacts, at 10% of the funds at risk within the range of their severity, whatever the mechanism: using a handle the attacker has no right to, making a wrapper accept an unverified decryption result, or producing a wrong computation result. These mechanisms are not separate impacts when they happen in a wrapper or the registry. A scenario table amount is paid for such a report only when its PoC also shows an impact of that row other than moving or freezing funds: the attacker decrypting a value they have no right to, or an impact whose root cause is in a host contract, for example a permission the ACL grants because of a bug in the ACL, a wrong result from FHEVMExecutor, or a forged decryption result accepted by KMSVerifier. The report is then paid the higher of that amount and the funds impact. This rule applies before the rule that a report is paid for its highest-reward impact.

Impacts that break confidentiality, integrity, verification or key management, and High impacts with no funds at risk, pay the amounts in the scenario table, whatever the value of the data involved. Learning part of a value counts as decrypting it when the method can be repeated to recover the whole value. Inference from information that is public by design never counts. A partial leak (one bit, a range, an equality check) pays the "With a precondition" amount of its row, unless the method can be repeated to recover the whole value. This applies also when the attacker gets the partial leak by computing on a handle they have no right to: the computation is not paid separately.

A precondition lowers the amount, not the severity. Normal use is what a user does to use the protocol as its documentation describes: wrapping, unwrapping and transferring confidential tokens, granting permissions to the applications they use, and requesting decryptions. An uncommon but legitimate action is any other action a user can take through the contracts in scope that does not hand the attacker their funds, keys or permissions. Phishing and other social engineering are out of scope, not downgraded. Attacks that need an admin to collude, to be compromised or to hand a privileged role to the attacker are out of scope. Bugs that no unprivileged caller can reach are not security issues and are not eligible. For this rule, KMS nodes and coprocessors count as unprivileged callers: a bug that needs up to one fewer than the threshold of them to act maliciously is eligible and paid in the "With a precondition" column. A wrong revert, view output or event payload that any caller gets is eligible as the Low impact "A contract fails to deliver what it promises", unless an honest off-chain component acting on it produces a higher impact; that report is paid at the off-chain result, as set out in the Off-chain components section. Attacks that only reach the attacker's own values, or applications the attacker deploys, are not eligible.

A report is paid once. When its PoC demonstrates more than one impact in scope, it is paid for the one with the highest reward. A permission that lasts longer or reaches further than it should is paid at its High impact, not as an unauthorized decryption or use of a handle without permission: a user-decryption delegation used after it expired or was revoked, a decryption signature accepted after invalidateDecryptionSignaturesBefore, or a transient permission that leaks into a later transaction or to another caller. A permanent brick of the protocol is paid at the permanent bricking row, even when it also freezes funds in the wrappers. Permanent freezing of wrapper funds is paid as a funds impact only when its root cause is in a wrapper or the registry. When its root cause is in a host contract, it is paid at the permanent bricking row (USD 50,000, or USD 25,000 with a precondition), even when the protocol is not bricked; this is the most such a report is paid.

Scenarios that this page does not map, including reports where it is unclear which row, impact or definition applies, are paid at Zama's discretion within the reward range of the severity of the impact the PoC demonstrates.

Rewards are paid in Confidential USDC (cUSDC, 0xe978F22157048E5DB8E5d07971376e86671672B2) on Ethereum, denominated in USD.

## Out of scope (program-specific)

__Off-chain components__

Zama Protocol uses off-chain components: coprocessors, KMS nodes, the relayer and the Gateway chain. They are not in scope.

1. A valid report shows a root cause in an in-scope contract. Reports that need a bug in or a misconfiguration of an off-chain component, or a threshold of KMS nodes or coprocessors acting maliciously, are out of scope.
2. Off-chain components are assumed to behave as described in the Zama Protocol documentation (https://docs.zama.org/protocol/protocol/overview/kms, https://docs.zama.org/protocol/protocol/overview/coprocessor and https://docs.zama.org/protocol/protocol/overview/gateway), as published when the report is submitted. Reports quote the passage they rely on. Up to one fewer than the threshold of KMS nodes or coprocessors may act maliciously.
3. A bug in an in-scope contract is in scope even when its impact completes off-chain. For example, the ACL grants a permission it should not, so an honest KMS decrypts a value for an unauthorized address.
4. For those reports, the PoC does not need to run the off-chain components. It must show, on-chain, the exact state or event an honest off-chain component would act on, and cite the documentation that says how the component acts on it. The PoC runs locally, as set out in the Proof of concept section, never against the live KMS nodes, coprocessors or relayer. Severity follows the off-chain result: for example, a contract bug that leads to an unauthorized decryption is paid at the decryption tier.
5. Claims about off-chain behaviour that the documentation does not describe are out of scope.

__Out of scope__

- Attacks that need the Protocol DAO, its multisigs, a pauser or any other privileged address to act maliciously, or the threshold or more of KMS nodes or coprocessors to collude. KMS nodes and coprocessors are not privileged addresses for this rule or for the default out-of-scope rule on privileged addresses: attacks that need up to one fewer than the threshold of them to act maliciously are in scope and paid in the "With a precondition" column.
- Applications built on FHEVM, including confidential tokens and token wrappers, unless they are in scope under the Assets section: valid in the registry at the block of the report's submission and on one of the implementations listed there.
- Griefing: attacks with no gain for the attacker whose only effect is to make other users' transactions fail or cost more, unless they meet an impact listed in scope.
- A denial of service that lasts only while the attacker keeps paying for gas or spam.
- Information that is public by design, and anything inferred from it, such as which branch a contract took: handles and what they encode; the caller, operands and results of each FHE operation and the events that record them; ACL grants and delegations; HCU consumption; values marked for public decryption.
- Behaviour the deployed contracts have on purpose:
    - permissions granted with allow or allowForDecryption can't be revoked;
    - a valid decryption proof verifies every time it is submitted, so replay protection is the calling application's job;
    - proofs from an old KMS context stay valid until governance destroys that context. Proofs without a context follow the current one;
    - the same input proof can be reused by the same user and contract;
    - anyone can clear a transaction's transient permissions with cleanTransientStorage;
    - the deny list only stops a denied account from calling allow, allowForDecryption and allowTransient;
    - pausing stops permission changes (including creating and revoking user-decryption delegations), FHE operations and input verification, but not decryption verification, signature invalidation or admin actions;
    - anyone who orders transactions, such as a block producer, can choose which public seed a random request gets, but cannot learn or bias the resulting value.
- Breaks, issues or any kind of problems of the cryptography itself: TFHE, the zero-knowledge proofs of encrypted inputs, cryptographic primitives and threshold decryption. This program covers the smart contracts in scope, not cryptographic primitives. A listed contract that accepts an invalid proof (a bad signature or threshold check in KMSVerifier or InputVerifier) is in scope.
- Code not deployed at the listed addresses or in the wrappers in scope: unreleased or undeployed code, mocks, tests and deployment scripts.
- Known issues, as defined in the Known issues and audits section of this page.

## Out of scope and rules

(none)

## Prohibited activities (program-specific)

(none)

## Known issues (0)

(none)
