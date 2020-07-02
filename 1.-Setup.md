# Setup

This library targets [.NET Standard 2.0](https://docs.microsoft.com/en-us/dotnet/standard/net-standard#net-implementation-support), so can be used across various platforms. The webportal client is a [typed client](https://docs.microsoft.com/en-us/aspnet/core/fundamentals/http-requests?view=aspnetcore-3.1#typed-clients), that uses `System.Net.Http.HttpClient` to make HTTP requests.

## Dependency Injection

With `Microsoft.Extensions.DependencyInjection`, the client can easily be configured and set up to work with any Skynet webportal.

```csharp
public void ConfigureServices(IServiceCollection services) {
    services.AddHttpClient<ISkynetWebPortal, SkynetWebPortal>(client => {
        client.BaseAddress = new Uri("https://siasky.net");
    });
}
```