## Making transactions

You can make a transaction using the `Send` method:
```cs
await client.Send(10, "Address", FaucetPayClient.Bitcoin); // Normal transaction
await client.Send(2, "Address", FaucetPayClient.Bitcoin, true); // Referral transaction
```
### Arguments
* The first argument (`1`) is the **amount to send in satoshis**..
* The second argument (`"SomeAddress"`) is the **address to send to**. 
* The third argument (`FaucetPayClient.Bitcoin`) is the **currency you want to use** (it's a `string` and you can always put it directly, `"BTC"`, but the constants are there for consistency).
* The fourth argument defines **whether or not the transaction is a referral payment**, by default, this is `false`.

### Returns

A `Task<SendResponse>`, with `SendResponse` containing data about the transaction.

## Checking the faucet's balance

You can check the balance using the `GetBalance` method:

