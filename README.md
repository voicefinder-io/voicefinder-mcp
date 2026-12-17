# Voicefinder MCP server

Official [Model Context Protocol](https://modelcontextprotocol.io) server for [Voicefinder](https://voicefinder.io), text to speech with the Voyager 1 model. You can generate voice-overs, dialogues and full audio pieces from your AI assistant: Claude, ChatGPT, Cursor, Claude Code or any other MCP client.

- 800+ voices in 55+ languages and accents, including Spanish from Spain and Latin America, Catalan, Basque and Galician
- Emotion tags (`[whispers]`, `[angry]`, `[excited]`…) with intensity, and free direction in square brackets
- Sound effects and royalty-free background music, mixed into a single MP3 or WAV
- 48 kHz studio audio, watermarked (AudioSeal + C2PA)
- Everything you generate lands in your Voicefinder studio project, where you can edit and download it

It is a **remote** server: nothing to install. You sign in with OAuth.

```
https://api.voicefinder.io/mcp
```

Registry name: `io.voicefinder/voicefinder` ([official MCP Registry](https://registry.modelcontextprotocol.io/v0/servers?search=io.voicefinder))

## Installation

There is nothing to download: add the server URL to your client and sign in with OAuth. Per client:

### Claude (claude.ai and desktop)
Settings → Connectors → Add custom connector → paste `https://api.voicefinder.io/mcp` → sign in to Voicefinder.

### Claude Code
```bash
claude mcp add --transport http voicefinder https://api.voicefinder.io/mcp
```
Then run `/mcp` inside Claude Code to sign in. Step-by-step guide: <https://voicefinder.io/en/mcp/claude-code>

### Cursor
Add to `~/.cursor/mcp.json`:
```json
{
  "mcpServers": {
    "voicefinder": { "url": "https://api.voicefinder.io/mcp" }
  }
}
```
Step-by-step guide: <https://voicefinder.io/en/mcp/cursor>

### ChatGPT
Settings → Apps & Connectors → create a connector with the URL `https://api.voicefinder.io/mcp` (developer mode).

### Any other client
Use the streamable HTTP transport with `https://api.voicefinder.io/mcp` and OAuth 2.1.

## Listings

[![Indexed on TensorBlock MCP Index](https://mcp-index.tensorblock.co/v1/servers/github-voicefinder-io-voicefinder-mcp-701ba0ef/badge.svg)](https://www.tensorblock.co/mcp/servers/github-voicefinder-io-voicefinder-mcp-701ba0ef)

[![Voicefinder MCP connector](https://glama.ai/mcp/connectors/io.voicefinder/voicefinder/badges/score.svg)](https://glama.ai/mcp/connectors/io.voicefinder/voicefinder)

- [Glama](https://glama.ai/mcp/connectors/io.voicefinder/voicefinder): browse the server's tools, check its quality score and try it online with the [MCP Inspector](https://glama.ai/mcp/inspector).
- [Official MCP Registry](https://registry.modelcontextprotocol.io/v0/servers?search=io.voicefinder): `io.voicefinder/voicefinder`
- [ClaudePluginHub](https://www.claudepluginhub.com/plugins/voicefinder-io-voicefinder): Claude Code plugin
- [Context7](https://context7.com/voicefinder-io/voicefinder-mcp): docs for coding agents

## Plugin and extension manifests

This repo doubles as a plugin for clients that install from GitHub:

- **Gemini CLI**: `gemini extensions install https://github.com/voicefinder-io/voicefinder-mcp` (`gemini-extension.json`)
- **Claude Code plugin**: `.claude-plugin/plugin.json` + `.mcp.json`
- **Cline and other agents**: step-by-step setup in [`llms-install.md`](llms-install.md), including the API-key header for clients without OAuth

## Tools

| Tool | What it does |
|---|---|
| `studio_projects` / `studio_create_project` | List or create studio projects |
| `studio_voices` | Search the catalogue by language, accent, gender, pitch or name |
| `studio_apply_script` | Write the script (one voice or a dialogue) into the project, free |
| `studio_estimate` | Quote the credits a generation will cost |
| `studio_generate` | Generate the takes, only after you confirm the quote |
| `studio_takes` | List the takes of each block |
| `studio_sound_catalog` | Sound effects you can place in the script |
| `studio_music` / `studio_set_music` | Royalty-free background music, with ducking under the voice |
| `studio_mix` | Mix the whole piece into one MP3 or WAV with a download link |
| `studio_pronunciation_list` / `studio_pronunciation_set` | Custom pronunciations |
| `studio_credits` | Your credit balance |
| `studio_cut_voice` / `studio_enhance` | Trim a take or clean up user audio |
| `studio_upload_audio` / `studio_user_audio` | Bring your own audio into the piece |
| `studio_share_project` | Share a project with a teammate by email |
| `studio_presets` / `studio_licence` | Delivery presets and the usage licence of a piece |

Generating spends credits. The assistant always shows you the estimate first and only generates after you say yes.

## Example prompts

- "Make a 30-second radio ad in Mexican Spanish for a coffee shop, upbeat voice, with light music."
- "Read this blog post with a calm British narrator and give me the MP3."
- "A two-voice dialogue: an angry customer and a patient support agent, with a phone ring at the start."

## Links

- Website: <https://voicefinder.io>
- MCP page: <https://voicefinder.io/en/mcp>
- REST API docs: <https://voicefinder.io/en/developers>
- Text to speech API: <https://voicefinder.io/en/text-to-speech-api>
- Support: support@voicefinder.io

## License

The contents of this repository (documentation and configuration examples) are MIT licensed. The Voicefinder service is subject to its [terms](https://voicefinder.io/legal/terms).
