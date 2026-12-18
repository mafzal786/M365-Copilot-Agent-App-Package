# Microsoft 365 Copilot Agent App Package

This repository contains a Microsoft 365 Copilot declarative-agent app package that uses a remote Model Context Protocol (MCP) server for stock and weather tools.

The package is configured to help users:

- Get a stock price for a publicly traded US company by ticker symbol.
- Get active US National Weather Service alerts for a state.
- Get a US weather forecast by latitude and longitude.

## Included files

| File | Purpose |
| --- | --- |
| `manifest.json` | Microsoft Teams app and Copilot agent manifest (version 1.31). |
| `declarativeAgent.json` | Defines the agent name, instructions, conversation starters, and MCP action. |
| `ai-plugin.json` | Defines the remote MCP server runtime, OAuth registration reference, and tool metadata. |
| `color.png` | Full-color app icon. |
| `outline.png` | Outline app icon. |

## Package contents

```text
manifest.json
declarativeAgent.json
ai-plugin.json
color.png
outline.png
```

## Prerequisites

Before installing the package, you need:

- Access to Microsoft 365 Copilot that supports declarative agents.
- Permission to upload custom app packages or publish apps in your Microsoft 365 organization.
- An accessible remote MCP server that exposes stock and weather tools.
- OAuth registration information for the MCP server.

## Configure the MCP server

The MCP runtime is configured in `ai-plugin.json`:

- Runtime type: `RemoteMCPServer`
- Authentication: `OAuthPluginVault`
- Registration reference: `reference_id`
- Server URL: `https://mcp-server.xxxxxxxxxx.centralus.azurecontainerapps.io/mcp`

Before deployment, replace the placeholder values:

1. Replace `<Registeration ID>` in `ai-plugin.json` with the OAuth registration ID created for the MCP server.
2. Replace the placeholder URL with the actual public MCP endpoint.
3. Ensure the MCP server exposes the following capabilities:
   - Stock price lookup by ticker symbol.
   - US weather alerts by state.
   - Weather forecast by latitude and longitude.

> **Security:** Do not commit client secrets or access tokens to this repository. Store them in the OAuth provider or Microsoft 365 app configuration where secrets are supported.

## Package for deployment

Create a ZIP archive containing all five files at the archive root:

```bash
zip copilot-agent-oauth-mcp-v2.zip manifest.json declarativeAgent.json ai-plugin.json color.png outline.png
```

Keep the manifest and referenced JSON/icon paths at the archive root. Do not place the files inside an additional directory.

## Install in Microsoft 365

1. Complete the MCP server and OAuth configuration described above.
2. Create the ZIP package.
3. Upload it through your organization's supported Microsoft 365, Teams, or Copilot app deployment flow.
4. Grant the required permissions and OAuth consent.
5. Open the agent in Microsoft 365 Copilot and test one of the starter prompts.

## Example prompts

- "What's the stock price of Tesla?"
- "Give me the weather alerts for Florida"
- "Give me the weather forecast for New York"

## Troubleshooting

- **The agent cannot call MCP tools:** Verify the MCP endpoint is reachable, uses HTTPS, and is allowed by the package manifest and organization network policy.
- **OAuth fails:** Confirm the registration ID is valid, the redirect and callback configuration matches the OAuth provider, and the signed-in user has consent.
- **Weather or stock data is unavailable:** Confirm the MCP server is running and that the tool is returning the expected data format. The agent is instructed not to invent unavailable results.
- **The package is rejected:** Validate `manifest.json`, `declarativeAgent.json`, and `ai-plugin.json` against their `$schema` URLs, and ensure all referenced files exist at the archive root.

## Customization

Update these fields for a different deployment:

- App name and descriptions in `manifest.json`.
- Developer, privacy, terms-of-use, and website URLs in `manifest.json`.
- Agent instructions and conversation starters in `declarativeAgent.json`.
- MCP endpoint and OAuth registration in `ai-plugin.json`.
- App icons in `color.png` and `outline.png`.

## License

No license file is currently included. All rights are reserved unless a license is added to this repository.