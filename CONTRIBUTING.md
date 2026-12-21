# Contributing

Contributions to G5e Azure DevOps Server MCP are welcome.

## Development requirements

- .NET 10 SDK
- Git

## Validate changes

From the repository root, restore, build, and run the test suite:

```powershell
dotnet restore G5e.AzureDevOpsServerMCP.slnx
dotnet build G5e.AzureDevOpsServerMCP.slnx -c Release --no-restore
dotnet test G5e.AzureDevOpsServerMCP.slnx -c Release --no-build
```

Please include or update tests for behavior changes and update the README or relevant project documentation when user-facing behavior changes. Do not include credentials, PATs, or other secrets in commits.

## Pull requests

Use the repository pull-request template. Explain the change, mention relevant risks, and report the exact validation commands you ran and their results.
