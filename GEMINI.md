# mazdek AI

Kurdish language tools, served by the remote MCP server `mazdek-ai`.

- Use `mazdek_translate` for any translation into or out of Kurdish (Kurmancî `ku`, Soranî `ckb`, Kirmanckî `zza`); it also covers 250+ other languages. Omit `source_language` to auto-detect.
- Use `mazdek_spellcheck` before presenting Kurdish text you wrote or edited. `mazdek_check_grammar` is the deeper, slower check.
- `mazdek_complete_diacritics` restores missing Kurdish diacritics (e.g. `e` → `ê`, `s` → `ş`).
- `mazdek_transliterate_sorani` converts Soranî between Arabic and Latin script.
- For inflected verb forms use `mazdek_find_verb` then `mazdek_conjugate_verb`; for numbers, amounts, clock times and dates in Kurdish use `mazdek_number_to_words`, `mazdek_amount_to_words`, `mazdek_time_to_words` and `mazdek_kurdish_date`. They are rule-based: prefer them to composing the forms yourself.
- The `mazdek_app_*` tools write Kurdish texts (invitations, speeches, poems, letters). Pass only details the user gave.
- Transcription is asynchronous: start with `mazdek_transcribe`, then poll `mazdek_transcription_result`.
- For long texts, split on paragraph boundaries and call a tool once per part.

The first call opens a browser window to sign in to a mazdek account. If the connection is not authorised yet, run `/mcp auth mazdek-ai`.
