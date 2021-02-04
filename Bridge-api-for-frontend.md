# Anyswap Bridge api

This API used for anyswap bridge frontend.

Endpoint: 
    https://bridgeapi.anyswap.exchange/v2/


## Deposit

### 1. Get the bridge info.

https://bridgeapi.anyswap.exchange/v2/serverInfo/chainid

Example: get the ethereum bridge info.

  https://bridgeapi.anyswap.exchange/v2/serverInfo/1
```
{
    "btc":{
        "PairID":"BTC",
        "SrcToken":{
            "ID":"BTC",
            "Name":"Bitcoin Coin",
            "Symbol":"BTC",
            "Decimals":8,
            "Description":"Bitcoin Coin",
            "DepositAddress":"1918DgsaJCsRF5E5rTp2AsE5XyFTF95tTQ",
            "DcrmAddress":"1918DgsaJCsRF5E5rTp2AsE5XyFTF95tTQ",
            "MaximumSwap":100,
            "MinimumSwap":0.01,
            "BigValueThreshold":20,
            "SwapFeeRate":0,
            "MaximumSwapFee":0,
            "MinimumSwapFee":0,
            "PlusGasPricePercentage":10,
            "DisableSwap":false
        },
        "DestToken":{
            "ID":"BTC",
            "Name":"Bitcoin Coin",
            "Symbol":"anyBTC",
            "Decimals":8,
            "Description":"cross chain bridge BTC to anyBTC",
            "DcrmAddress":"0x49ADdC76569402cf893C015ac69A177Aaf4e822B",
            "ContractAddress":"0x51600b0cff6bbf79e7767158c41fd15e968ec404",
            "MaximumSwap":100,
            "MinimumSwap":0.01,
            "BigValueThreshold":10,
            "SwapFeeRate":0.001,
            "MaximumSwapFee":0.01,
            "MinimumSwapFee":0.002,
            "PlusGasPricePercentage":1,
            "DisableSwap":false
        }
    }
}
```
Get more bridge config info [here](https://github.com/anyswap/CrossChain-Bridge/blob/master/params/config-example.toml).

### 2. Register account and get deposit address.

https://bridgeapi.anyswap.exchange/v2/register/receiveAccount/chainID/coinType

Example: get the bitcoin deposit address.

https://bridgeapi.anyswap.exchange/v2/register/0xC03033d8b833fF7ca08BF2A58C9BC9d711257249/1/BTC
```
{
    "msg":"Success",
    "info":{
        "BindAddress":"0xC03033d8b833fF7ca08BF2A58C9BC9d711257249",
        "P2shAddress":"3JtGZKogfzRC48yBQCrCxgyD4iEMSasXan",
        "RedeemScript":"14c03033d8b833ff7ca08bf2a58c9bc9d7112572497576a91457c7083cd9bd69c96f70a0e30f7c61d70ae0166e88ac",
        "RedeemScriptDisasm":"c03033d8b833ff7ca08bf2a58c9bc9d711257249 OP_DROP OP_DUP OP_HASH160 57c7083cd9bd69c96f70a0e30f7c61d70ae0166e OP_EQUALVERIFY OP_CHECKSIG"
    }
}
```
The P2SH btc address is receive account's deposit address. After deposit BTC to the p2sh address(more then 1 confirm), receive account will get anyBTC token on ethereum.

## Withdraw

Withdraw anyBTC(ethereum) to bitcoin network need to call the anyBTC contract's `Swapout` api.

```
    amount: withdraw btc amount.
    bindaddr: withdraw btc address.
    function Swapout(uint256 amount, string memory bindaddr) 
```

anyBTC contract address on ethereum: [0x51600B0CfF6Bbf79E7767158C41FD15e968Ec404](https://etherscan.io/address/0x51600B0CfF6Bbf79E7767158C41FD15e968Ec404)

anyBTC contract code: [here](https://etherscan.io/address/0x51600B0CfF6Bbf79E7767158C41FD15e968Ec404#code)

After the anyBTC swapout transaction confirmed, withdraw BTC address will receive BTC on bitcoin network.

