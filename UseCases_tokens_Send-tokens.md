# Use Cases, Scenario’s, Walkthroughts - for tokens

[back to main page](https://github.com/ionomy/ion/wiki/Tokens)

## Case "Send tokens"

**Scenario**: Perform basic operations with tokens

**Feature**: Sending tokens

**Actor**: Any user

**Summary**:

When sending tokens, a user needs to specify the tokengroup ID, the recipient ION address and the amount of tokens to send. (At the moment, coin control isn't implemented.)

- While the precision of regular ION transactions is 8 decimals after the decimal separator (which is the same as with Bitcoin), a token
creator can specify how many decimals after the decimal separator he wants for his token group. DarkMatter for example knows a 13
decimal precision after the decimal separator.
- The tokengroup ID is a unique identifier that is linked to a token group. For more information on linking tokengroup ID's to token names
and token tickers, see the case "[View information related to a token group](UseCases_tokens_View-token-information.md)".

The command to use is: `sendtoken [TOKENGROUPID] [IONADDRESS] [AMOUNT]`

**Preconditions**: 

- The user must have tokens to send

**Steps**: 

If you do not know the tokengroup ID of the token you want to send, one way to find the tokengroup ID:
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
**Additional options for finding groupid of tokens**  
`$ gettokenbalance`  
`$ tokeninfo all`  

Send the token:
```
# Send 123 HULK to address TvmCNkpRjY7S52FcPKcqGkdVd4mtFbvxhp
$ sendtoken bytzreg1zwh4vrkuk5l4lsm2uxsud4pzkag8kcr8aelyuwuhv3ze5h0vpjzqqgqpjtk TvmCNkpRjY7S52FcPKcqGkdVd4mtFbvxhp 123
e96f3474f717df79e49f4343d56d454fda79f8c4f3b04e3ecf6073219dbcd3b

```

**Postconditions**:

- The tokens have been send to the recipient
- When needed, fees are paid automatically

**Related use cases**:

- Case "[View information related to a token group](UseCases_tokens_View-token-information.md)"