# Creating a new token.

### Generate a new wallet address to receive XDM
```
$ getnewaddress

g7hdTS73rTb8HB1NUB9aicaUm6vvWDGg8t
```

**Send that address at least 1 XDM and at least 0.1 ION for fees and token attachment**

### Verify token balance
```
$ gettokenbalance

  {
   "groupIdentifier": "tion1zv08wr3jqdyqp03vwhq6v4jccyzxqvc0vlyacfcpmtmxuygj2fgsszyfkxj",
    "ticker": "XDM",
    "name": "DarkMatter",
    "balance": "100.0000000000000"
  },
```
### Get token info for XDM 
```
$ tokeninfo groupid tion1zv08wr3jqdyqp03vwhq6v4jccyzxqvc0vlyacfcpmtmxuygj2fgsszyfkxj

{
  "groupIdentifier": "tion1zv08wr3jqdyqp03vwhq6v4jccyzxqvc0vlyacfcpmtmxuygj2fgsszyfkxj",
  "txid": "9e071b2647f40f937b9f688a16a7e5919106e12fb344a1cf7ec63c76e1be62c7",
  "ticker": "XDM",
  "name": "DarkMatter",
  "decimalPos": 13,
  "URL": "https://raw.githubusercontent.com/ioncoincore/ATP-descriptions/master/ION-testnet-XDM.json",
   "status": [
}
```
### Create Token 

The syntax for creating a new token is as follows: 

`$ configuretoken  [TICKER] [NAME] [DECIMALPOS] [URL] [DOCUMENTHASH]` 

In our example we are creating a test token with the following attributes

**Name:** HulkToken  
**Ticker:** HULK  
**Decimal Positions:** 0  
**URL:** https://raw.githubusercontent.com/CeForce/hulktoken/master/hulk.json  
**Docment Hash:** 367750e31cb276f5218c013473449c9e6a4019fed603d045b51e25f5db29283a   


**Name:** Max 30 characters.
**Ticker:** Max 10 characters.
**Decimal positions:** Max 16. (More positions after the decimal separator means less positions before the decimal separator, with a maximum of 18 for both together.)
**URL:** Link to the json file containing the token information, including summary and contact (follow the link above to see example of json format). Maxiumum URL length is 98.
**Document Hash:** Hash of json file from the URL link.

** Create your token **
```
$ configuretoken HULK HulkToken 0 https://raw.githubusercontent.com/CeForce/hulktoken/master/hulk.json 367750e31cb276f5218c013473449c9e6a4019fed603d045b51e25f5db29283a true
{
  "groupID": "bytzreg1zwh4vrkuk5l4lsm2uxsud4pzkag8kcr8aelyuwuhv3ze5h0vpjzqqgqpjtk",
  "transaction": "0ba881d184889f2e734a3426e245556e9ffb77debfe5acf7db5be5e036c583fd"
}
$ generate 1
```
### Verify token creation
```
$ tokeninfo groupid bytzreg1zwh4vrkuk5l4lsm2uxsud4pzkag8kcr8aelyuwuhv3ze5h0vpjzqqgqpjtk
[
  {
    "groupID": "bytzreg1zwh4vrkuk5l4lsm2uxsud4pzkag8kcr8aelyuwuhv3ze5h0vpjzqqgqpjtk",
    "specification": {
      "ticker": "HULK",
      "name": "HulkToken",
      "metadata_url": "https://raw.githubusercontent.com/CeForce/hulktoken/master/hulk.json",
      "metadata_hash": "367750e31cb276f5218c013473449c9e6a4019fed603d045b51e25f5db29283a",
      "decimal_pos": 0
    }
  }
]

```

### Find Authority Token address

```
$ scantokens start bytzreg1zwh4vrkuk5l4lsm2uxsud4pzkag8kcr8aelyuwuhv3ze5h0vpjzqqgqpjtk
{
  "success": true,
  "searched_items": 552,
  "unspents": [
    {
      "txid": "0ba881d184889f2e734a3426e245556e9ffb77debfe5acf7db5be5e036c583fd",
      "vout": 0,
      "address": "TgkvvSMABZd2KCskKNPVKg8Sn8Ltuxbgfd",
      "scriptPubKey": "20af560edcb53f5fc36ae1a1c6d422b7507b6067ee7e4e3b9764459a5dec0c8400083a000000000000feb6757576a91451b97c30bf38034fd3c9b384e8abb2ae86c0648088ac",
      "amount": 0.00000001,
      "amountSat": 1,
      "tokenType": "authority",
      "tokenAuthorities": "mint melt child rescript subgroup configure",
      "height": 312
    }
  ],
  "total_tokenValue": "0",
  "total_tokenValueSat": 0.00000000,
  "total_tokenAuthorities": "mint melt child rescript subgroup configure"
}

```
The authority address is auto-created in the token creation process. 

In this case the Authority Address of HULK is: `TgkvvSMABZd2KCskKNPVKg8Sn8Ltuxbgfd`

It is best to back up the private key of this address in order to ensure you don't lose access to the authority token

## Mint Tokens
Minting tokens will cost a further 0.5 XDM (at time of writing). The maximum amount coin tokens you can mint is determined by the
decimal position set during token configuration: the total number of decimal positions before and after the decimal separator is max 18.
The syntax for minting tokens is as follows:

`$ minttoken [GROUPID] [Address] [Amount]`

Create an address to received minted tokens
```
$ getnewaddress HULK

TcurrjJcVQNF22pWN35BryVqRyPdeB6Tzo
```

Send the mint command using the Group ID of your created token, the address we just created, followed by the amount of tokens you would like to mint
```
$ minttoken bytzreg1zwh4vrkuk5l4lsm2uxsud4pzkag8kcr8aelyuwuhv3ze5h0vpjzqqgqpjtk TcurrjJcVQNF22pWN35BryVqRyPdeB6Tzo 100000  

b07f48e32a5c90b97d4ba1b6dc762f0bea539f8841cd1b7b5a132c98e7bd915a
```
A TXid (transaction ID) means the transaction was valid and coins were minted, wait for 1 confirmation on the tx.

### Verify your minted balance

```
$ gettokenbalance

{
    "groupID": "bytzreg1zwh4vrkuk5l4lsm2uxsud4pzkag8kcr8aelyuwuhv3ze5h0vpjzqqgqpjtk",
    "ticker": "HULK",
    "name": "HulkToken",
    "balance": "100000",
    "authorities": "mint melt child rescript subgroup configure"
}
```

Token creation process is complete. 


### Related Use Cases 

[Use Cases - Send Tokens](https://github.com/ionomy/ion/wiki/UseCases_tokens_Send-tokens.md) 
