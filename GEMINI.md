# mazdek AI

Kurdish language tools, served by the remote MCP server `mazdek-ai`.

- Use `mazdek_translate` for any translation into or out of Kurdish (Kurmancî `ku`, Soranî `ckb`, Kirmanckî `zza`); it also covers 250+ other languages. Omit `source_language` to auto-detect.
- Use `mazdek_spellcheck` before presenting Kurdish text you wrote or edited. `mazdek_check_grammar` is the deeper, slower check.
- `mazdek_complete_diacritics` restores missing Kurdish diacritics (e.g. `e` → `ê`, `s` → `ş`).
- `mazdek_transliterate_sorani` converts Soranî between Arabic and Latin script.
- Transcription is asynchronous: start with `mazdek_transcribe`, then poll `mazdek_transcription_result`.
- For long texts, split on paragraph boundaries and call a tool once per part.

The first call opens a browser window to sign in to a mazdek account. If the connection is not authorised yet, run `/mcp auth mazdek-ai`.
