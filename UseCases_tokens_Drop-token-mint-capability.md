# Use Cases, Scenarios, Walkthroughs - for tokens

## Case "Drop token mint capability"

**Scenario**: Create and distribute the XDM token according to the IEO

**Feature**: Dropping token authorities

**Actor**: Token authority owners

**Summary**:

Unlike with the ION native tokens (ION and xION), user tokens cannot be created through staking. However, when one has the correct
authority (a 'mint authority' for that specific token), a user can create new user tokens through direct minting using the `minttoken` command.

When creating a new token group (see e.g. [Create management tokens](UseCases_tokens_Create-Management-Tokens)), the token creator receives
two token coins:
- A token authority coin
- A token mint coin

The token authority coin initially has all current authorities enabled for that specific token group:
- **Mint**: create new tokens
- **Melt**: destroy tokens
- **Child**: create new authority coins
- **Rescript**: (reserved) allow changing scripts (contract) connected to token coins
- **Subgroup** create token subgroups

The token mint coin is an output of a transaction that has more tokens coming out of a transaction than going into the transaction: 
the transaction creates new tokens. A user is only able to create a token mint transaction when they own a token mint authority for
that specific token group.

This use case describes scanning the blockchain for token mint authorities for a specific coin, dropping token authorities
(here: dropping the token mint authority) and verifying that the chain no longer holds a mint authority for a specific coin.

The command to use is:
- `droptokenauthorities [TOKENGROUPID] [TRANSACTIONID] [OUTPUTNR] [authorityflag1] (authorityflag2) (authorityflag..)`: drop the specified authorities from the authority output of the specified tokengroup located at the specified transaction output.

To drop the mint authority, `mint` should be specified in the list of authority flag parameters.

*The current case is written for dropping the mint authority for the test token HULK, but can be generalized to dropping any authority for any token group.*

**Preconditions**: 

- The token group has been created and the needed tokens have been minted.

**Steps**: 

HULK is a token that should have a provable max of 10000 HULK. To set and verify this limit, follow the steps below.

_Look up the token group ID of HULK_

```
$ tokeninfo ticker HULK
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

_Scan the blockchain for token authorities for HULK_
```
$ scantokens start bytzreg1zwh4vrkuk5l4lsm2uxsud4pzkag8kcr8aelyuwuhv3ze5h0vpjzqqgqpjtk
{
  "success": true,
  "searched_items": 562,
  "unspents": [
    {
      "txid": "fe96f3474f717df79e49f4343d56d454fda79f8c4f3b04e3ecf6073219dbcd3b",
      "vout": 0,
      "address": "TvmCNkpRjY7S52FcPKcqGkdVd4mtFbvxhp",
      "scriptPubKey": "20af560edcb53f5fc36ae1a1c6d422b7507b6067ee7e4e3b9764459a5dec0c8400027b00b6757576a914eb58257064cb974df650c190cdb9198ff7cd518088ac",
      "amount": 0.00000001,
      "amountSat": 1,
      "tokenType": "amount",
      "tokenAmount": "123",
      "tokenAmountSat": 123,
      "height": 314
    },
    {
      "txid": "fe96f3474f717df79e49f4343d56d454fda79f8c4f3b04e3ecf6073219dbcd3b",
      "vout": 1,
      "address": "Tc5oPs3sKyshB6W78oZJWgUDTc45NzFvQq",
      "scriptPubKey": "20af560edcb53f5fc36ae1a1c6d422b7507b6067ee7e4e3b9764459a5dec0c84000425860100b6757576a9141e7279e3ec8274c1ca773a287802cb836c7103e288ac",
      "amount": 0.00000001,
      "amountSat": 1,
      "tokenType": "amount",
      "tokenAmount": "99877",
      "tokenAmountSat": 99877,
      "height": 314
    },
    {
      "txid": "b07f48e32a5c90b97d4ba1b6dc762f0bea539f8841cd1b7b5a132c98e7bd915a",
      "vout": 1,
      "address": "Tnh1cTYxZF8tGKoenLGGgJ3YPa42ZgzJK5",
      "scriptPubKey": "20af560edcb53f5fc36ae1a1c6d422b7507b6067ee7e4e3b9764459a5dec0c84000800000000000000feb6757576a91492cc7db22c3267aa8d056502fd74bfad2e146f0988ac",
      "amount": 0.00000001,
      "amountSat": 1,
      "tokenType": "authority",
      "tokenAuthorities": "mint melt child rescript subgroup configure",
      "height": 313
    }
  ],
  "total_tokenValue": "100000",
  "total_tokenValueSat": 0.00100000,
  "total_tokenAuthorities": "mint melt child rescript subgroup configure"
}
```

The `scantokens` command returns:
- All coins that are tokens
- All coins that are token authorities
- The total amount of tokens
- The aggregated set of token authorities

The above resuls show that there is 1 coin that is a token authority
(`b07f48e32a5c90b97d4ba1b6dc762f0bea539f8841cd1b7b5a132c98e7bd915a:1`), and this coin has all possible authoritities (mint, melt, child, rescript, subgroup).

_Identify coins in our wallet that hold HULK token authorities_

The command to list coins in our wallet that hold token authorities is: 
`listtokenauthorities (TOKENGROUPID) (BYTZADDRESS)`. List all HULK authorities that we own using the command:

```
$ listtokenauthorities bytzreg1zwh4vrkuk5l4lsm2uxsud4pzkag8kcr8aelyuwuhv3ze5h0vpjzqqgqpjtk
[
  {
    "groupID": "bytzreg1zwh4vrkuk5l4lsm2uxsud4pzkag8kcr8aelyuwuhv3ze5h0vpjzqqgqpjtk",
    "txid": "b07f48e32a5c90b97d4ba1b6dc762f0bea539f8841cd1b7b5a132c98e7bd915a",
    "vout": 1,
    "ticker": "HULK",
    "address": "Tnh1cTYxZF8tGKoenLGGgJ3YPa42ZgzJK5",
    "tokenAuthorities": "mint melt child rescript subgroup configure"
  }
]

```

This shows that the only token authority on the blockchain is in our wallet.

_Explicitly drop authorities from a token authority coin_

Call the `droptokenauthorities` command on the tokengroup ID for HULK, and explicitly provide the transactionhash and transaction
output number of the token authority that you want to alter. Also provide which token authority flags to drop; when specifying all existing
flags or when specifying `all`, the complete authority will be removed.

In the case of HULK, we want to remove the `mint` authority and the `configure` authority.

```
$ droptokenauthorities bytzreg1zwh4vrkuk5l4lsm2uxsud4pzkag8kcr8aelyuwuhv3ze5h0vpjzqqgqpjtk b07f48e32a5c90b97d4ba1b6dc762f0bea539f8841cd1b7b5a132c98e7bd915a 1 mint configure
{
  "groupID": "bytzreg1zwh4vrkuk5l4lsm2uxsud4pzkag8kcr8aelyuwuhv3ze5h0vpjzqqgqpjtk",
  "transaction": "b07f48e32a5c90b97d4ba1b6dc762f0bea539f8841cd1b7b5a132c98e7bd915a",
  "vout": 1,
  "coin": "COutput(b07f48e32a5c90b97d4ba1b6dc762f0bea539f8841cd1b7b5a132c98e7bd915a, 1, 2) [0.00000001]",
  "script": "20af560edcb53f5fc36ae1a1c6d422b7507b6067ee7e4e3b9764459a5dec0c84000800000000000000feb6757576a91492cc7db22c3267aa8d056502fd74bfad2e146f0988ac",
  "destination": "Tnh1cTYxZF8tGKoenLGGgJ3YPa42ZgzJK5",
  "authorities_former": "mint melt child rescript subgroup configure",
  "authorities_new": "melt child rescript subgroup"
}

```

_Verify the new authorities_
To verify that there are no token mint authorities for HULK on the blockchain, run the scan command again:
```
$ 
11:58:09
scantokens start bytzreg1zwh4vrkuk5l4lsm2uxsud4pzkag8kcr8aelyuwuhv3ze5h0vpjzqqgqpjtk


11:58:09
{
  "success": true,
  "searched_items": 562,
  "unspents": [
    {
      "txid": "fe96f3474f717df79e49f4343d56d454fda79f8c4f3b04e3ecf6073219dbcd3b",
      "vout": 0,
      "address": "TvmCNkpRjY7S52FcPKcqGkdVd4mtFbvxhp",
      "scriptPubKey": "20af560edcb53f5fc36ae1a1c6d422b7507b6067ee7e4e3b9764459a5dec0c8400027b00b6757576a914eb58257064cb974df650c190cdb9198ff7cd518088ac",
      "amount": 0.00000001,
      "amountSat": 1,
      "tokenType": "amount",
      "tokenAmount": "123",
      "tokenAmountSat": 123,
      "height": 314
    },
    {
      "txid": "fe96f3474f717df79e49f4343d56d454fda79f8c4f3b04e3ecf6073219dbcd3b",
      "vout": 1,
      "address": "Tc5oPs3sKyshB6W78oZJWgUDTc45NzFvQq",
      "scriptPubKey": "20af560edcb53f5fc36ae1a1c6d422b7507b6067ee7e4e3b9764459a5dec0c84000425860100b6757576a9141e7279e3ec8274c1ca773a287802cb836c7103e288ac",
      "amount": 0.00000001,
      "amountSat": 1,
      "tokenType": "amount",
      "tokenAmount": "99877",
      "tokenAmountSat": 99877,
      "height": 314
    },
    {
      "txid": "b07f48e32a5c90b97d4ba1b6dc762f0bea539f8841cd1b7b5a132c98e7bd915a",
      "vout": 1,
      "address": "Tnh1cTYxZF8tGKoenLGGgJ3YPa42ZgzJK5",
      "scriptPubKey": "20af560edcb53f5fc36ae1a1c6d422b7507b6067ee7e4e3b9764459a5dec0c84000800000000000000feb6757576a91492cc7db22c3267aa8d056502fd74bfad2e146f0988ac",
      "amount": 0.00000001,
      "amountSat": 1,
      "tokenType": "authority",
      "tokenAuthorities": "mint melt child rescript subgroup configure",
      "height": 313
    }
  ],
  "total_tokenValue": "100000",
  "total_tokenValueSat": 0.00100000,
  "total_tokenAuthorities": "mint melt child rescript subgroup configure"
}

```
In this case, there is 1 token authority for HULK, and it does not include the mint authority nor the configure authority.

**Postconditions**:

- The only HULK authority on the blockchain does not have a mint authority

**Related use cases**:

- Case "[Create Management Tokens](UseCases_tokens_Create-Management-Tokens)"
- Case "[Find token authorities](UseCases_tokens_Find-token-authorities)"
- Case "[View information related to a token group](UseCases_tokens_View-token-information)"