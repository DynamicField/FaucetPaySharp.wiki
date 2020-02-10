## Making transactions

You can make a transaction, using the `Send` method:
```cs
await client.Send(10, "SomeAddress", FaucetPayClient.Bitcoin); // Normalt transaction
await client.Send(2, "SomeAddress", FaucetPayClient.Bitcoin, true); // Referral transaction
```
* The **first argument** (`1`) is the **amount to send in satoshis**..
* The **second argument** (`"SomeAddress"`) is the **address to send to**. 
* The **third argument** (`FaucetPayClient.Bitcoin`) is the **currency you want to use** (it's a `string` and you can always put it directly, `"BTC"`, but the constants are there for consistency).
* The **fourth argument** defines **whether or not the transaction is a referral payment**, by default, this is `false`.