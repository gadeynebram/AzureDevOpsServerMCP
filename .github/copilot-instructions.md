# Repository guidance

- The primary implementation is the .NET solution at the repository root.
- Target framework and shared package versions are configured in `Directory.Build.props` and `Directory.Packages.props`.
- Keep Azure DevOps integration behind the existing application/domain abstractions and follow the current project boundaries.
- The MCP server uses Streamable HTTP at `/mcp`; do not introduce PATs or organization URLs from request-controlled headers.
- Validate changes with `dotnet build G5e.AzureDevOpsServerMCP.slnx -c Release` and `dotnet test G5e.AzureDevOpsServerMCP.slnx -c Release`.
- Preserve the existing package naming and central package management conventions.