# mazdek AI — Kurdish language tools for AI assistants

[mazdek AI](https://mazdek.ai) is a Kurdish-first speech and language platform by mazdek GmbH (Switzerland). This repository holds the configuration files that connect its hosted [MCP](https://modelcontextprotocol.io) server to AI assistants and coding agents. The server itself is a hosted service; there is nothing to install or run locally.

```
https://api.mazdek.ai/api/mcp
```

Streamable HTTP. Listed in the official MCP registry as `ai.mazdek/mazdek-ai`.

## What your assistant can do with it

| Tool | What it does |
|---|---|
| `mazdek_translate` | Translate between 250+ languages, with dedicated engines for Kurdish (Kurmancî `ku`, Soranî `ckb`, Kirmanckî/Zazakî `zza`) |
| `mazdek_spellcheck` | Spelling, standardisation, punctuation and context errors in Kurdish, plus about 90 other languages |
| `mazdek_check_grammar` | AI grammar check with word-level suggestions, strongest for Kurdish |
| `mazdek_complete_diacritics` | Restore missing Kurdish diacritics (`e` → `ê`, `s` → `ş`, …) |
| `mazdek_transliterate_sorani` | Convert Soranî between Arabic and Latin script |
| `mazdek_transcribe` + `mazdek_transcription_result` | Speech-to-text for an audio or video link, with dedicated Kurdish speech recognition |
| `mazdek_list_translate_languages`, `mazdek_list_spellcheck_languages` | The supported languages |

Typical uses: localising an app or website into Kurdish, proofreading Kurdish copy before it ships, subtitling Kurdish recordings, and reading Kurdish sources while you work in another language.

## Connect

You need a mazdek account ([sign up](https://mazdek.ai)). Most clients connect by sign-in: paste the address, a browser window opens, you approve the connection. You can disconnect at any time under Settings › API › Connected apps.

### Claude (claude.ai, Claude Desktop)

Open the connector directory and search for **mazdek AI**, or add `https://api.mazdek.ai/api/mcp` as a custom connector.

### ChatGPT

Add a custom connector (app) in the ChatGPT settings with the address `https://api.mazdek.ai/api/mcp` and OAuth as the authentication method.

### Cursor

Add to `~/.cursor/mcp.json` (or `.cursor/mcp.json` in a project):

```json
{
  "mcpServers": {
    "mazdek-ai": { "url": "https://api.mazdek.ai/api/mcp" }
  }
}
```

### VS Code

Add to `.vscode/mcp.json`:

```json
{
  "servers": {
    "mazdek-ai": { "type": "http", "url": "https://api.mazdek.ai/api/mcp" }
  }
}
```

### Gemini CLI

```bash
gemini extensions install https://github.com/mazdek-stack/mazdek-ai-mcp
```

### Claude Code

```bash
claude mcp add --transport http mazdek-ai https://api.mazdek.ai/api/mcp
```

### With an API key instead of sign-in

For scripts, CI and clients without a browser, send an API key from Settings › API as a header. Key connections also get the text-to-speech tools (`mazdek_text_to_speech`, `mazdek_list_voices`).

```json
{
  "mcpServers": {
    "mazdek-ai": {
      "url": "https://api.mazdek.ai/api/mcp",
      "headers": { "Authorization": "Bearer mazdek_sk_..." }
    }
  }
}
```

Never commit a key to a repository.

## Good to know

- Long texts: split on paragraph boundaries and call a tool once per part.
- Transcription is asynchronous: start it, then poll for the result.
- Spell checking, diacritic completion, transliteration and the language lists do not use up your account's allowance; translation, grammar checking and transcription do.

## Links

- Documentation: <https://mazdek.ai/docs>
- Terms: <https://mazdek.ai/terms> · Privacy: <https://mazdek.ai/privacy>
- Support: <support@mazdek.ai>

## Licence

The configuration files here are MIT-licensed. The mazdek AI name and logo are trademarks of mazdek GmbH. Use of the hosted service is governed by the [terms](https://mazdek.ai/terms).
