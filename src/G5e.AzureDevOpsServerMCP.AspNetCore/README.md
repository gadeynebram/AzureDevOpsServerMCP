# G5e.AzureDevOpsServerMCP.AspNetCore

ASP.NET Core integration package for registering the G5e Azure DevOps MCP services and tools in an existing MCP host.

## Registration

```csharp
using G5e.AzureDevOpsServerMCP.AspNetCore;

var builder = WebApplication.CreateBuilder(args);
builder.Services.AddDevOpsServerMcpServices(builder.Configuration);

builder.Services
    .AddMcpServer()
    .AddDevOpsServerMCP()
    .WithHttpTransport(options => options.Stateless = true);
```

Configure `AzureDevOps:OrganizationUrl` at host startup. Requests that call tools must provide the relevant collection-specific PAT header, such as `X-AzureDevOps-Pat-DefaultCollection`. Do not expose PATs in source-controlled configuration.

See the [repository README](../../README.md) for running the standalone server and the currently implemented tools.
