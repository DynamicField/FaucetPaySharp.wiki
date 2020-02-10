If you're _not_ using ASP.NET Core, [[follow this tutorial instead|Getting started]].

## First steps

First, add the [`FaucetPaySharp.AspNetCore` NuGet package](https://www.nuget.org/packages/FaucetPaySharp.AspNetCore/) to your project, if you haven't done so, this will also add the `FaucetPaySharp` package, so no need to install it!

Once that is done, go to your **`Startup.cs` file** and use `AddFaucetPaySharp` in your services, **inside the `ConfigureServices` method** (make sure you added the using statement `using FaucetPaySharp.AspNetCore;`):
```cs
services.AddFaucetPaySharp(config => 
{
    config.ApiKey = "MyApiKey";
});
```
(Note: Avoid storing your API key directly in code, a better option would be to use `appsetings.json` to store the API key.)

The `FaucetPayClient` will be added to your dependencies map, and you can now **use it** using **dependency injection**.

## Use it

To use the `FaucetPayClient`, you must **inject** it, for this example, we are going to use a controller (but this also works with Razor Pages, no worries!):

```cs
public class HomeController : Controller
{
    private readonly FaucetPayClient _client;
    public HomeController(FaucetPayClient client)
    {
        _client = client; // Store the FaucetPayClient.
    }

    public async Task<IActionResult> Index()
    {
        ViewData["CurrentBalance"] = await _client.GetBalance(FaucetPaySharp.Bitcoin);
        return View(); // We now have the current faucet's bitcoin balance in ViewData :D
    }
}
```

***

Congratulations! You can now learn to use the **FaucetPayClient* in the [[Using the API]] page!