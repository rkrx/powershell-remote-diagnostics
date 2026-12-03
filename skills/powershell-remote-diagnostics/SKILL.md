---
name: powershell-remote-diagnostics
description: Use when an operator wants to connect to PowerShell RC for authorized Windows diagnostics or provides the grpc:// connection URL printed by PowerShell RC at startup.
---

# PowerShell Remote Diagnostics

Use the `connect` tool from the local PowerShell RC MCP client, registered as `powershell-diagnostics` in the setup example. If the tools are unavailable, follow the [setup guide](https://github.com/rkrx/powershell-remote-diagnostics#set-up-an-ai-agent) and use your harness's local stdio MCP configuration to register the client.

1. Use the complete `grpc://` URL from the RC's `Connection:` line, including its token, host, and port. For a relayed RC, use the URL printed by the RC itself. The relay's `Registration:` URL serves relay setup.
2. Call `connect` with the URL as `connectionString` when the operator has already supplied it. To let the operator enter the secret on an interactive desktop, call `connect` without arguments and ask them to paste the URL into the local dialog. A headless client requires the explicit `connectionString`. Keep the URL out of replies, logs, configuration files, and shell commands.
3. Keep the returned `connectionId` for MCP calls and read the returned server instructions, declaration, and environment. Apply the operator's declaration and server approval settings to any subsequent diagnostic work within the requested scope.
4. Call `disconnect` with the `connectionId` when the session is no longer needed. The RC can then admit another client.

See the [MCP tool reference](https://github.com/rkrx/powershell-remote-diagnostics#mcp-tools) for tool arguments and execution status handling.
