# Fuzz seed corpora

Seed provenance lives here, next to — never inside — the corpus directories:
a file inside a corpus dir would itself be fed to the harness as a seed.

## `format/` (regression corpus for `WebhookFormatFuzz`)

- `full-fields.bin` — hand-written full-coverage input: a severity selector byte
  and all NUL-delimited string fields (summary, key, details, source, a
  custom-detail entry, and the Telegram chat id), with `"`, `\`, a raw newline,
  and the Slack entity characters `&`/`<`/`>` in values to pin the JSON
  escaping, the entity transform, and the Slack/Telegram differential. The NUL-delimited format
  is trivial for the mutator to reach from scratch, so this corpus exists as the
  landing place for findings (each committed as a seed plus a named regression
  test), not to buy coverage. It has no topic part, so it pins the topic-less body.
  Measured to change no mutation score (recorded 2026-08-07).
- `topic.bin` — `full-fields.bin` plus an eighth NUL-delimited part, the Telegram topic
  `forum-topic`. The harness takes that part's `String.hashCode()` with the sign bit
  cleared as the message thread id (an absent or empty part is 0, no topic), so this seed
  sends `message_thread_id` 415388035 and pins its round trip as a JSON number. Added as
  the landing place for the topic field, not measured against a mutation score.
- `silent.bin` — `topic.bin` plus a ninth NUL-delimited part, the Telegram silent
  severities `hush`. The harness takes the low four bits of that part's `String.hashCode()`
  as a mask, bit `i` selecting `IncidentSeverity.values()[i]` (an absent or empty part is
  none); `hush` gives `0b0010`, which is `{ERROR}`, and the seed's first byte `0x01` selects
  `ERROR`, so this seed is both silent and in a topic: it pins `"disable_notification":true`
  as the body's last field, after `link_preview_options`. (`silent` would give `0b0101`,
  which misses `ERROR`.) Added as the landing place for the silent-severities field, not
  measured against a mutation score.

## `retryAfter/` (regression corpus for `WebhookRetryAfterFuzz`)

The harness reads each input twice: whole, decoded as UTF-8 and handed to
`TelegramTextFormat.botApiRetryAfter` and the format's `retryAfter` hook (oracle 1, garbage
in), and split, as a big-endian `long` in its first eight bytes followed by a UTF-8
description that it wraps in the Bot API's 429 body (oracle 2, round trip).

- `canonical-429.json` — the Bot API's 429 error body as its server writes it,
  `{"ok":false,"error_code":429,"description":"Too Many Requests: retry after 35","parameters":{"retry_after":35}}`,
  taken from the Bot API page's `ResponseParameters` and `tdlib/telegram-bot-api`'s
  `Query.cpp`. Oracle 1 reads it as a 35-second wait; oracle 2 reads its first eight
  bytes, `{"ok":fa`, as `n` = 8872776721799734881 and the rest as the description.
- `retry-after-35.bin` — the oracle-2 layout written out: `n` = 35 as eight big-endian
  bytes (`00 00 00 00 00 00 00 23`), then `Too Many Requests: retry after 35`. Oracle 1
  reads it as no wait.

Both exist as the landing place for findings (each committed as a seed plus a named
regression test), not to buy coverage, and have not been measured against a mutation
score.

## `migrateToChatId/` (regression corpus for `WebhookMigrateToChatIdFuzz`)

The harness reads each input as `WebhookRetryAfterFuzz` does: whole, decoded as UTF-8 and
handed to `TelegramTextFormat.botApiMigrateToChatId` and to the `movedTo` hook of a
basic-group format and of a supergroup format (oracle 1, garbage in), and split, as a
big-endian `long` in its first eight bytes followed by a UTF-8 description that it wraps in
the Bot API's 400 body (oracle 2, round trip), once more with `"retry_after":35` ahead of
the id, read by both Bot API readers (oracle 3, the shared walker's differential).

- `canonical-400.json` — the Bot API's 400 for a basic group upgraded to a supergroup, as
  its server writes it,
  `{"ok":false,"error_code":400,"description":"Bad Request: group chat was upgraded to a supergroup chat","parameters":{"migrate_to_chat_id":-1001234567890}}`,
  in the field order of `tdlib/telegram-bot-api`'s `Query.cpp` (`JsonQueryError::store`)
  with the description and parameter of `Client.cpp`'s `check_chat_access`. Oracle 1 reads
  it as -1001234567890 and moves the basic group there; oracle 2 reads its first eight
  bytes, `{"ok":fa`, as `n` = 8872776721799734881, which is no supergroup id.
- `migrate-1001234567890.bin` — the oracle-2 layout written out: `n` = -1001234567890 as
  eight big-endian bytes (`ff ff ff 16 e1 c4 ed 2e`), then
  `Bad Request: group chat was upgraded to a supergroup chat`. Oracle 1 reads it as no move.

Both exist as the landing place for findings (each committed as a seed plus a named
regression test), not to buy coverage, and have not been measured against a mutation
score.
