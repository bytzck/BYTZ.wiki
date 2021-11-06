# Creating a new token.
### Create Token 

The syntax for creating a new token is as follows: 

`$ configuretoken  [TICKER] [NAME] [DECIMALPOS] [URL] [DOCUMENTHASH] [true|false]` 

In our example we are creating a test token with the following attributes

**Name:** RegtestToken<br>
**Ticker:** RTTOK <br>
**Decimal Positions:** 0  <br>
**URL:** https://github.com/bytzcurrency/ATP-descriptions/blob/main/regtest/test_token_1.json<br>
**Document Hash:** bbcec1b365e12371997dd8ab0c968a7f571da96772da9ed481f65b08571ef250<br>


**Name:** Max 30 characters.<br>
**Ticker:** Max 10 characters.<br>
**Decimal positions:** Max 16. (More positions after the decimal separator means less positions before the decimal separator, with a maximum of 18 for both together.)<br>
**URL:** Link to the json file containing the token information, including summary and contact (follow the link above to see example of json format). Maxiumum URL length is 98.<br>
**Document Hash:** Hash of json file from the URL link using encodetokenmetadata<br>

** Create your token **
Generate the metadata for your token
```
encodetokenmetadata "{\"atp\":{\"version\":1,\"type\":\"regular\"},\"ticker\":\"RTTOK\",\"name\":\"Regtest_Token\",\"chain\":\"BYTZ.regtest\",\"summary\":\"Regtest token. For Test Only.\", \"description\":\"For testing on regtest\",\"creator\":\"bytzck\",\"external_url\":\"https://github.com/bytzcurrency/bytz\",\"attributes_url\":\"https://github.com/bytzcurrency/ATP-descriptions/blob/main/regtest/test_token_1.json\"}"

{
  "hash": "bbcec1b365e12371997dd8ab0c968a7f571da96772da9ed481f65b08571ef250",
  "hex_data": "7b0a202022617470223a207b0a2020202276657273696f6e223a20312c0a2020202274797065223a2022726567756c6172220a20207d2c0a2020227469636b6572223a20225254544f4b222c0a2020226e616d65223a2022526567746573745f546f6b656e222c0a202022636861696e223a20224259545a2e72656774657374222c0a20202273756d6d617279223a20225265677465737420746f6b656e2e20466f722054657374204f6e6c792e222c0a2020226465736372697074696f6e223a2022466f722074657374696e67206f6e2072656774657374222c0a2020226372656174configuretoken RTTOK RegtestToken 0 https://github.com/bytzcurrency/ATP-descriptions/blob/main/regtest/test_token_1.json bbcec1b365e12371997dd8ab0c968a7f571da96772da9ed481f65b08571ef250 true6f72223a20226279747a636b222c0a20202265787465726e616c5f75726c223a202268747470733a2f2f6769746875622e636f6d2f6279747a63757272656e63792f6279747a222c0a202022617474726962757465735f75726c223a202268747470733a2f2f6769746875622e636f6d2f6279747a63757272656e63792f4154502d6465736372697074696f6e732f626c6f622f6d61696e2f726567746573742f746573745f746f6b656e5f312e6a736f6e220a207d"
}
```

```
$ configuretoken RTTOK RegtestToken 0 https://github.com/bytzcurrency/ATP-descriptions/blob/main/regtest/test_token_1.json bbcec1b365e12371997dd8ab0c968a7f571da96772da9ed481f65b08571ef250 true
{
  "groupID": "bytzreg1zd4077w2tk2ct4wqfd4er3esasgxmvkeehknwumrea4h0tx3nz7sqta2cgp",
  "transaction": "e698e9801e21b487a56a3ed6a5dbfed9e1bcce91a23b25e0f15088313dda236f"
}
$ generate 1
```
### Verify token creation
```
$ tokeninfo groupid bytzreg1zwh4vrkuk5l4lsm2uxsud4pzkag8kcr8aelyuwuhv3ze5h0vpjzqqgqpjtk
[
  {
    "groupID": "bytzreg1zd4077w2tk2ct4wqfd4er3esasgxmvkeehknwumrea4h0tx3nz7sqta2cgp",
    "specification": {
      "ticker": "RTTOK",
      "name": "RegtestToken",
      "metadata_url": "https://github.com/bytzcurrency/ATP-descriptions/blob/main/regtest/test_token_1.json",
      "metadata_hash": "bbcec1b365e12371997dd8ab0c968a7f571da96772da9ed481f65b08571ef250",
      "decimal_pos": 0
    }
  }
]
```

### Find Authority Token address

```
$ scantokens start bytzreg1zd4077w2tk2ct4wqfd4er3esasgxmvkeehknwumrea4h0tx3nz7sqta2cgp
{
  "success": true,
  "searched_items": 559,
  "unspents": [
    {
      "txid": "e698e9801e21b487a56a3ed6a5dbfed9e1bcce91a23b25e0f15088313dda236f",
      "vout": 0,
      "address": "ToUnTGw6jJirXPrVFTvFieigDzmMJae1K3",
      "scriptPubKey": "206aff79ca5d9585d5c04b6b91c730ec106db2d9cded377363cf6b77acd198bd00082e000000000000feb6757576a9149b74a427280ee8eec0d9f8384825144bfcde412288ac",
      "amount": 0.00000001,
      "amountSat": 1,
      "tokenType": "authority",
      "tokenAuthorities": "mint melt child rescript subgroup configure",
      "height": 314
    }
  ],
  "total_tokenValue": "0",
  "total_tokenValueSat": 0.00000000,
  "total_tokenAuthorities": "mint melt child rescript subgroup configure"
}
```
The authority address is auto-created in the token creation process. 

In this case the Authority Address of RTTOK is: `ToUnTGw6jJirXPrVFTvFieigDzmMJae1K3`

It is best to back up the private key of this address in order to ensure you don't lose access to the authority token

## Mint Tokens
Minting tokens will cost a further 0.5 XDM (at time of writing). The maximum amount coin tokens you can mint is determined by the
decimal position set during token configuration: the total number of decimal positions before and after the decimal separator is max 18.
The syntax for minting tokens is as follows:

`$ minttoken [GROUPID] [Address] [Amount]`

Create an address to received minted tokens
```
$ getnewaddress RTTOK
TxGaeEmrXx7xvWsBVz1fcKTcmQj7ScuMko

```

Send the mint command using the Group ID of your created token, the address we just created, followed by the amount of tokens you would like to mint
```
$ minttoken bytzreg1zd4077w2tk2ct4wqfd4er3esasgxmvkeehknwumrea4h0tx3nz7sqta2cgp TxGaeEmrXx7xvWsBVz1fcKTcmQj7ScuMko 10000
66b4880f044319264e9cf30e13070e5fd7d0b70e3df6908f2785cb163c1dbdea

```
A TXid (transaction ID) means the transaction was valid and coins were minted, wait for 1 confirmation on the tx.

### Verify your minted balance

```
$ gettokenbalance
{
    "groupID": "bytzreg1zd4077w2tk2ct4wqfd4er3esasgxmvkeehknwumrea4h0tx3nz7sqta2cgp",
    "ticker": "RTTOK",
    "name": "RegtestToken",
    "balance": "10000",
    "authorities": "mint melt child rescript subgroup configure"
}
```

Token creation process is complete. 


### Related Use Cases 

[Use Cases - Send Tokens](UseCases_tokens_Send-tokens)
