# Spark (Lightspark)

- Page: https://immunefi.com/bug-bounty/spark-lightspark/scope/
- Max bounty: $50,000
- KYC required: yes
- Paused: yes
- Invite only: no
- Program type: Blockchain/DLT
- PoC required for: blockchain_dlt - critical
- End date: (none)

## Assets in scope (2)

- [blockchain_dlt] https://github.com/buildonspark/spark — Blockchain/DLT - Spark Blockchain
- [blockchain_dlt] https://www.spark.money/ — Primacy of Impact (primacy of impact)

## Asset notes

(none)

## Impacts in scope (2)

- [blockchain_dlt] Critical: Direct loss of funds
- [blockchain_dlt] Critical: Permanent freezing of funds (fix requires hardfork)

## Impact notes

(none)

## Rewards

- [blockchain_dlt] Critical: maxReward=$50,000, minReward=$10,000, rewardCalculationPercentage=10, rewardModel=range

## Reward notes

#### Reward Calculation for Critical Level Reports

For critical Blockchain/DLT bugs, the reward amount is 10% of the funds directly affected, capped at the maximum critical reward USD 50 000. However, a minimum reward of USD 30 000 is to be rewarded in order to incentivize security researchers against withholding a bug report.

For critical Blockchain/DLT bugs with a non-funds-at risk impact, the reward will be paid out as follows: 

* Permanent freezing of funds (fix requires hardfork)  
  \[USD 10 000\] 

For critical Blockchain/DLT bugs, the reward is dependent on the ratio between the funds at risk, which includes all affected projects on top of the respective blockchain/DLT, and the market cap according to the average between CoinMarketCap.com and CoinGecko.com, calculated at the time the bug report is submitted. 

NOTE: Regarding the SSPs, we reward: 
(1) protocol vulnerabilities allowing a malicious SSP to steal from users, and 
(2) SSP implementation bugs that expose SSP to theft, aka where a user can steal money from the SSP.

#### Reward Payment Terms

Payouts are handled by the Spark team directly and are denominated in USD. However, payments are done in USDC on ETH.

The calculation of the net amount rewarded is based on the average price between CoinMarketCap.com and CoinGecko.com at the time the bug report was submitted. No adjustments are made based on liquidity availability.

## Out of scope (program-specific)

**Blockchain/DLT Specific:**

* 0-confirmation (0-conf) transactions with Replace-By-Fee (RBF) enabled are excluded from this program. Vulnerabilities or attack vectors that rely solely on the ability to replace unconfirmed transactions are not eligible for bounty consideration.  
* Any vulnerabilities related to malicious Spark Operators (SOs)
* Anything regarding L1 token transactions as this is not currently enabled in production
* API crashes and DoS related attacks
* Any vulnerability that requires a malicious or compromised Spark Service Provider (SSP) to execute, with the following exceptions:
- Vulnerabilities where a malicious SSP could steal funds from users (failures in the protocol's protection against malicious SSPs)
- Bugs in SSP code/logic that enable unauthorized theft of SSP reserves


We make this distinction because the protocol should defend against a malicious SSP stealing user funds. However, bugs in our SSP implementation that expose SSP reserves are the SSP's responsibility to fix and are eligible for bounties.

## Out of scope and rules

(none)

## Prohibited activities (program-specific)

(none)

## Known issues (2)

- The configuration templates checked into the Spark repository, including so.template.config.yaml and docker/operator.config.yaml, set service_authz.mode: 1 (AuthzModeDisabled) and leave ip_allowlist empty. These templates are intended as starting points for local development and testing, not as representative production configurations, and Spark is not deployed using them. Reports should not rely on these values. (https://github.com/buildonspark/spark/blob/main/so.template.config.yaml)
- The current Spark implementation doesn't handle L1 re-orgs. (https://github.com/buildonspark/spark)
