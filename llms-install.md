# Installing the Voicefinder MCP server (for AI agents)

Voicefinder is a **remote** MCP server. There is nothing to clone, build or run locally.

- URL: `https://api.voicefinder.io/mcp`
- Transport: Streamable HTTP
- Auth, option A (preferred): OAuth 2.1. Add the URL and the client opens the Voicefinder sign-in in the browser.
- Auth, option B (clients without OAuth): an API key in a header. The user creates a free account at https://voicefinder.io, then copies a key from https://voicefinder.io/app/developers#mcp. Send it as `Authorization: Bearer YOUR_API_KEY` (or `x-api-key: YOUR_API_KEY`).

## Cline

Add this to `cline_mcp_settings.json`:

```json
{
  "mcpServers": {
    "voicefinder": {
      "type": "streamableHttp",
      "url": "https://api.voicefinder.io/mcp",
      "headers": { "Authorization": "Bearer YOUR_API_KEY" },
      "disabled": false
    }
  }
}
```

Ask the user for the API key; never invent one. If the user's client supports OAuth for remote servers, you can leave out `headers`.

## Check that it works

Call `studio_credits` (free) or `studio_voices` with `language: "en"` (free). Generating audio (`studio_generate`) spends credits: always call `studio_estimate` first, show the quote to the user and only generate after they say yes.
