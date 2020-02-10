# Introduction

You can use the `FaucetPayClient` to use the FaucetPay.io API. Obviously.

## Error handling

When an error occurs after making the request to the API, a `FaucetPaySharpException` gets thrown.  
This special exception class also gives information about the exact error that occurred, and can be determined using the `HasError` method.

```cs
try
{
    await client.Send(100, "SomeAddress", FaucetPayClient.Bitcoin);
}
catch (FaucetPaySharpException e) when (e.HasError(FaucetPayError.InsufficientFunds))
{
    Console.WriteLine("Yikes, we're out of Bitcoin!");
}
```

## Currencies

Currencies are sent and stored as `string`.

However, currency constants are present in `FaucetPayClient`, such as `FaucetPayClient.Bitcoin`, which is `"BTC"`.
If a currency has been added to the API, and the library has not yet been updated to include those new currencies, feel free to make your own constants.

## Cryptocurrency values

Currently, there are two ways to store cryptocurrency values, **satoshis** and **coin values**.

**Satoshis** are stored as **`long`** and **coin values** are stored as **`decimal`**.

You can use the extensions present in `CryptocurrencyExtensions`, to convert coin values to satoshis and vice versa:

```cs
long satoshisFromCoin = 0.00001000m.ToSatoshi(); // = 1000 satoshis
decimal coinFromSatoshis = 1000.ToCoinValue(); // = 0.00001000 [Coin]
```

# Using the client

## Making transactions

You can make a transaction using the `Send` method:
```cs
var result = await client.Send(10, "Address", FaucetPayClient.Bitcoin);      // Normal transaction
var result = await client.Send(2, "Address", FaucetPayClient.Bitcoin, true); // Referral transaction
```
### Arguments
* The first argument (`1`) is the **amount to send in satoshis**..
* The second argument (`"SomeAddress"`) is the **address to send to**. 
* The third argument (`FaucetPayClient.Bitcoin`) is the **currency you want to use**.
* The fourth argument defines **whether or not the transaction is a referral payment**, by default, this is `false`.

### Returns

A `Task<SendResponse>`, with `SendResponse` containing data about the transaction.

## Checking the faucet's balance

You can check the balance using the `GetBalance` method:

```cs
var balance = await client.GetBalance(FaucetPayClient.Bitcoin);
```

### Arguments
* The first argument (`FaucetPayClient.Bitcoin`) is the currency.

### Returns

A `Task<BalanceResponse>`, with `SendResponse` containing data about the faucet balance of the specified currency.