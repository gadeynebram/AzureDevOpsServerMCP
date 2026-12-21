# G5e Azure DevOps Server MCP

A .NET MCP server and reusable integration packages for working with Azure DevOps Server, including on-premises deployments.

## Requirements

- .NET 10 SDK
- An Azure DevOps Server organization/collection and a Personal Access Token with the permissions required by the tools you use

## Run the MCP server

Configure the server's base URL using `AzureDevOps:OrganizationUrl` in application configuration or the `AZURE_DEVOPS_ORG_URL` environment variable. The URL must not include a collection name. For example:

```powershell
$env:AZURE_DEVOPS_ORG_URL = "https://devops.example.com/tfs"
dotnet run --project src/G5e.AzureDevOpsServerMCP.Server --launch-profile http
```

The development HTTP profile listens on `http://localhost:5135`; the MCP endpoint is `http://localhost:5135/mcp`. The server also exposes `/health`.

Configure your MCP client to connect using Streamable HTTP at `/mcp`. Each tool call supplies the collection and project (and repository for repository operations). Supply a collection-specific PAT header for the collection, for example `X-AzureDevOps-Pat-DefaultCollection`. Do not commit PATs in configuration files; use your MCP client's secret/input mechanism. Use HTTPS when connecting over a network.

`OrganizationUrl` is configured at server startup and is intentionally not accepted from request headers. This prevents request-time endpoint switching.

## Available tools

- `wit_get_work_item` — retrieve a work item and its comments
- `wit_work_item_write_create` — create a work item
- `wit_add_work_item_comment` — add a work item comment
- `wit_update_work_item_comment` — update a work item comment
- `repo_create_branch` — create a repository branch
- `wit_add_artifact_link` — link a branch to a work item
- `repo_create_pull_request` — create a pull request and link it to a work item

## Build and test

Run from the repository root:

```powershell
dotnet restore G5e.AzureDevOpsServerMCP.slnx
dotnet build G5e.AzureDevOpsServerMCP.slnx -c Release --no-restore
dotnet test G5e.AzureDevOpsServerMCP.slnx -c Release --no-build
```

## Reusable NuGet packages

The release workflow publishes the reusable Domain, Application, Configuration, AzureDevOps, Tools, and AspNetCore packages to GitHub Packages. The standalone server is an executable host and is not included in that package set. See the project README files under `src/` for package details.

## License

This project is distributed under the MIT License. See [LICENSE.md](LICENSE.md) for the applicable copyright and license terms.
