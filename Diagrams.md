# Sequence
Here sequence diagram that represent what happens under hood in contracts

![alt text](https://github.com/Intercoin/StakingContract/blob/assets/images/diagram.sequence.png)

# Example with several factories

Diagram represent a case with several factories. Each of them can produce own CommunityStakingPools.
Keep in mind several things
- Uniswap pair can be common for any CommunityCoins from any CommunityCoinFactories, but user can redeem only from that factory where he have community coins
- stake tokens can do via ETH, via paying token, via reversed tokens and finally directly Uniswap LP that can be obtained via redeem function
- CommunityCoinFactory can manage only that CommunityCoin that it produced. the same is about CommunityCoin. it can call issueWalletTokens only to factory that created it
- all erc777 tokens present on diagram

|**token name**|**produced by**|**holders**|
|-|-|-|
|Comunity Coins(CC)|CommunityCoinFactory|users|
|Uniswap LP tokens|UniswapPair|users, CommunityCoin|

![alt text](https://github.com/Intercoin/StakingContract/blob/assets/images/diagram.hierarchy.png)
