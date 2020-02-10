If you're using **ASP.NET Core**, **[[follow this tutorial instead|Getting started with ASP.NET Core]]**.

## First steps

First, add the [`FaucetPaySharp` NuGet package](https://www.nuget.org/packages/FaucetPaySharp/) to your project, if you haven't done so.

Let's start by creating the `FaucetPayClient`, which will be used to use the API (let's assume that we are in an async method) :
```cs
var client = FaucetPayClient.Create(new ApiConfig
{
    ApiKey = "MyApiKey"
});
```
The `ApiConfig` parameter contains information to configure the client, such as the API key.

(_Note_: Avoid storing your API key directly in code, prefer more secure alternatives, such as an external file.)

***

**Congratulations!** You can now learn to use the `FaucetPayClient` in the [[Using the API]] page!

