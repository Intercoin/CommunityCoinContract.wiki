# Sequence
Here sequence diagram that represent what happens under hood in contracts

![alt text](https://github.com/Intercoin/StakingContract/blob/assets/images/diagram.sequence.png)

# Example with several factories

Diagram represent a case with several factories. Each of them can produce own StakingContracts(pools).
Keep in mind several things
- Uniswap pair can be common for any StakingContracts from any StakingFactories, but user can redeem only from that factory where he have wallet tokens
- stake tokens can do via ETH, via paying token, via reversed tokens and finally directly Uniswap LP that can be obtained via redeem function
- StakingFactory can manage only that StakingContract that it produced. the same is about StakingContract. it can be call issueWalletTokens only to Factory that created it
- all erc777 tokens present on diagram

|**token name**|**produced by**|**holders**|
|-|-|-|
|Wallet Tokens(WT)|StakingFactory|users|
|Uniswap LP tokens|UniswapPair|users, StakingContract|

![alt text](https://github.com/Intercoin/StakingContract/blob/assets/images/diagram.hierarchy.png)
