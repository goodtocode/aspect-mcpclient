# Goodtocode.McpClient

## .NET support policy

- `.NET 11` is the primary/current development and validation target.
- Libraries publish compatibility assets for the current .NET release plus the two previous LTS releases supported by this policy. Today that is `net11.0`, `net10.0`, and `net8.0`.
- When the current .NET release is LTS, publish only the current LTS and the previous LTS.
- When support rolls forward, retire the oldest TFM in the next major package release after consumer-impact review and CI consumer validation.
- `net8.0` is retained as legacy LTS compatibility; it is no longer Microsoft-serviced, so new applications must not deploy on .NET 8.
- Package dependency groups are aligned to each TFM's Microsoft major version. Net10/Net8 consumers are never required to absorb .NET 11 dependencies merely because the package author develops with the current SDK.

## Framework policy

The package is built with **.NET 11 as the primary/current target**, plus the two previous LTS targets:

| Target | Role |
| --- | --- |
| `net11.0` | Primary/current STS target |
| `net10.0` | Previous LTS compatibility target |
| `net8.0` | Older LTS compatibility target; Microsoft no longer services .NET 8, so new deployments should not use it |

When the current .NET release is LTS, the package will support the current LTS plus the previous LTS. NuGet selects the matching asset, so net8/net10 consumers are not required to move to .NET 11.

[![NuGet CI/CD](https://github.com/goodtocode/aspect-mcpclient/actions/workflows/gtc-mcpclient-nuget.yml/badge.svg)](https://github.com/goodtocode/aspect-mcpclient/actions/workflows/gtc-mcpclient-nuget.yml)

A standardized, resilient client library for Model Context Protocol (MCP) communication in .NET. Designed for developers who need reliable, typed, and transport-agnostic messaging between MCP-compliant AI agents and services.

## Features
- Strongly-typed envelope model for all MCP operations
- Transport-agnostic: works with HTTP, gRPC, and other protocols
- Built-in support for result and problem handling
- Continuation and paging for large data sets
- Batch operations for efficient multi-message processing
- Extensible serialization via `IMcpSerializer`
- Easy integration with .NET DI and HttpClient
- Compatible with custom delegating handlers (e.g., for authentication)

## Installation

Install via NuGet:

    dotnet add package Goodtocode.McpClient

## Usage

### 1. Register McpClient with `IServiceCollection`

#### Use Case 1: Client Credential Flow

You can register your own `HttpClient` and custom delegating handler (such as from `Goodtocode.SecuredHttpClient`) for secure, resilient communication:

    using Goodtocode.McpClient.Client;
    using Goodtocode.SecuredHttpClient; // For token handler
    using Microsoft.Extensions.DependencyInjection;

    // Register a secured HttpClient for MCP communication
    services.AddClientCredentialHttpClient(
        configuration,
        clientName: "McpSecuredClient",
        baseAddress: new Uri("https://mcp-agent.example.com")
    );

    services.AddTransient<IMcpClient>(sp =>
    {
        var httpClientFactory = sp.GetRequiredService<IHttpClientFactory>();
        var httpClient = httpClientFactory.CreateClient("McpSecuredClient");
        return new McpHttpClient(httpClient);
    });

#### Use Case 2: On-Behalf-Of (OBO) Flow for Downstream API Calls

This flow allows your application to acquire an access token on behalf of a signed-in user and use it to call downstream APIs securely.

    using Microsoft.AspNetCore.Authentication.OpenIdConnect;
    using Microsoft.Identity.Web;
    using Goodtocode.SecuredHttpClient;
    using Goodtocode.McpClient.Client;

    // Register authentication and OBO token acquisition
    services.AddAuthentication(OpenIdConnectDefaults.AuthenticationScheme)
        .AddMicrosoftIdentityWebApp(configuration.GetSection("EntraExternalId"))
        .EnableTokenAcquisitionToCallDownstreamApi()
        .AddInMemoryTokenCaches()
        .AddDownstreamApi("BackendApi", configOptions =>
        {
            configOptions.BaseUrl = configuration["BackendApi:BaseUrl"];
            configOptions.Scopes = [$"api://{configuration["BackendApi:ClientId"]}/.default", "User.Read"];
        });

    // Register a secured HttpClient for OBO flow
    services.AddAccessTokenHttpClient(options =>
    {
        options.ClientName = "McpOboClient";
        options.BaseAddress = new Uri(configuration["BackendApi:BaseUrl"]);
        options.MaxRetry = 5;
    });

    // Register McpHttpClient using the OBO HttpClient
    services.AddTransient<IMcpClient>(sp =>
    {
        var httpClientFactory = sp.GetRequiredService<IHttpClientFactory>();
        var httpClient = httpClientFactory.CreateClient("McpOboClient");
        return new McpHttpClient(httpClient);
    });

### 2. Send a Typed MCP Request

    using Goodtocode.McpClient.Client;

    var mcpClient = serviceProvider.GetRequiredService<IMcpClient>();

    var request = new MyRequestType { /* ... */ };
    var envelope = await mcpClient.SendAsync<MyRequestType, MyResponseType>(
        operation: "my-operation",
        path: "/api/endpoint",
        request: request
    );

    if (envelope.HasResult)
    {
        var result = envelope.Result;
        // Handle result
    }
    else if (envelope.HasProblem)
    {
        var problem = envelope.Problem;
        // Handle error
    }

### 3. Envelope Model

All MCP responses are wrapped in an `Envelope<T>`:

    public class Envelope<T>
    {
        public string Operation { get; }
        public string CorrelationId { get; }
        public DateTimeOffset SentUtc { get; }
        public T? Result { get; }
        public Problem? Problem { get; }
        public Continuation? Continue { get; }
        public IReadOnlyDictionary<string, string>? Metadata { get; }
        public bool HasResult => Result != null && Problem == null;
        public bool HasProblem => Problem != null;
    }

### 4. Paging and Batch Support

- Use `PageResult<T>` for paged data.
- Use `BatchItem<T>` for batch operations.

### 5. Custom Serialization

You can provide your own serializer by implementing `IMcpSerializer` and passing it to `McpHttpClient`.

### 6. Communicating Between MCP Agents

- Standardize all requests and responses using the envelope model.
- Use correlation IDs for traceability.
- Handle problems and errors using the `Problem` type.
- Use continuation tokens for streaming or paged data.
- Secure communication with delegating handlers (e.g., `TokenHandler` from `Goodtocode.SecuredHttpClient`).

## Options

- `McpSendOptions`: Control correlation, idempotency, timeout, and headers.
- `IMcpSerializer`: Plug in custom serialization (default: System.Text.Json).

## License

MIT

## Contact

- [GitHub Repo](https://github.com/goodtocode/aspect-mcpclient)
- [@goodtocode](https://twitter.com/goodtocode)

## Version History

| Version | Date       | Changes                       |
|---------|------------|-------------------------------|
| 1.1.0   | 2026-01-22 | Initial version               |
## Compatibility and Support

Published packages target .NET 8, .NET 10, and .NET 11. The repository development SDK is pinned in `global.json`; package consumers do not need the repository SDK version and can use a supported SDK for their selected target framework. New development is validated against all three target frameworks. End-of-life target frameworks will be removed in a future breaking release, as documented in the changelog.

This is an open-source, best-effort support project. Supported versions, security reporting, and support expectations are documented in [SECURITY.md](SECURITY.md) and [SUPPORT.md](SUPPORT.md).

## Release Policy

Releases are maintainer-owned, use Semantic Versioning, preserve public compatibility within major versions, and publish package artifacts only from the protected CI/CD workflow. Package versions are not changed for local baseline work. Deterministic packages include SourceLink metadata, XML API documentation, symbols, and package-validation results. Release notes and support-impacting changes must be recorded in [CHANGELOG.md](CHANGELOG.md).
