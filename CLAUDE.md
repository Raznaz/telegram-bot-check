# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Commands

```
npm run dev      # tsx watch, reads .env (needs BOT_TOKEN)
npm run build    # tsc -> dist/ (only src/ is compiled)
npm start        # node dist/index.js
npm run check    # no-Telegram smoke test: scripts/check.ts
```

- There is no linter and no test framework. `npm run check` is the only automated proof: it hits the **live** voda.uz.ua API, so its result depends on the current feed (it needs at least one outage), and it runs the `Store` against a temp SQLite file. It is a single script — no way to run one case in isolation; edit `scripts/check.ts` instead.
- Typecheck only: `npx tsc --noEmit`. `scripts/` is outside `tsconfig` `include`, so tsc does not check it.
- Requires Node >= 24: the DB uses built-in `node:sqlite` (prints an `ExperimentalWarning`, expected). Config comes from `.env` (see `.env.example`): `BOT_TOKEN`, `DB_PATH`, `POLL_INTERVAL_MIN` (validated in `src/config.ts`, must be >= 15).
- Run only one bot instance per token (long polling + one SQLite file).

## Architecture

Telegram bot (grammY, ESM, strict TS) that notifies users about water outages in Uzhhorod from https://voda.uz.ua/. User-facing text is Ukrainian by default, Russian via `/lang ru`, English via `/lang en` (`src/i18n.ts`; every new message needs `uk`, `ru` and `en` entries; the supported languages are the `LANGS` tuple).

Data flow, which spans several files:

1. `src/parser/voda-uz.ts` — the site is WordPress, so it uses the REST API (`/wp/v2/posts`), **not HTML scraping**. Posts are treated as outages by a regex on the *title*; a `(відновлено|виконано|завершено)` suffix in the title means `status: "restored"`. `fetchOutages()` has a 5-minute in-memory cache (`force=true` bypasses it; only the scheduler does that) so user commands don't hit the site. `fetchOutagesSince(days)` serves `/history` (periods in `HISTORY_PERIODS` = 7/30/90) with its own 5-minute cache per period. Dates are taken from `date_gmt`.
2. `src/scheduler.ts` — polls every `POLL_INTERVAL_MIN`, with exponential backoff on failure (cap 4h). It diffs against `seen_outages` (id -> status); a new id or a status change is an event. First run only seeds (flag in DB via `isSeeded`/`markSeeded`) and sends nothing. `markSeen` is done *before* sending on purpose (prefer a lost notification over duplicates after restarts).
3. `src/notify.ts` — matches an event to subscribers by case-insensitive **substring** of the keyword in title+body (users subscribe by street/district stem, e.g. "мартин", because the site text inflects names). A 403 from Telegram deletes that user (cascades to subscriptions).
4. `src/db/index.ts` — `Store` wraps `node:sqlite`; schema is an inline SQL string (no migration framework — changing it needs an explicit migration for existing DB files; see `migrateUsersLangCheck`, which rebuilds `users` because SQLite can't alter a `CHECK`, and the `lang` CHECK must list every language in `LANGS`). Tables: `users(lang)`, `subscriptions(chat_id, keyword)`, `seen_outages`, plus the seeded flag.
5. `src/bot.ts` + `src/commands/*` — one `registerX(bot, store)` per command. A middleware in `bot.ts` ignores non-private chats and auto-creates the user, so handlers can rely on `store.getLang(ctx.chat.id)`. The same middleware cancels a pending "enter street name" dialog (`cancelAwaitingSubscribe`) when a command or menu button arrives. The catch-all `message:text` handler (hint) must stay registered **last**. `/schedule` reuses `fetchOutages`/`formatOutage`/`matchesKeyword`; `/history` filters `fetchOutagesSince` by the user's subscriptions and splits output with `splitMessages` (4000-char limit).
6. `src/menu.ts` + `src/screen.ts` — button-driven UI. `menu.ts` holds the persistent reply keyboard (history, schedule, subscriptions, settings) and `commandList` for `setMyCommands`. Menu handlers use `bot.hears(menuLabels(action), ...)`, which matches labels in **all** languages, because the keyboard may remain in the user's previous language. `showScreen` edits the message on an inline-button press and sends a new one otherwise. Inline callback data is limited to 64 bytes and comes from the client: subscription delete buttons use `sub:del:<sha1 prefix of keyword>` (`keywordHash`/`findByHash`, searched only among the chat's own subscriptions), and `history:<days>` is validated against `HISTORY_PERIODS`.

`src/index.ts` wires config -> Store -> bot -> scheduler, registers the Telegram command menu (uk default, ru/en for `language_code: "ru"`/`"en"`), and handles SIGINT/SIGTERM.

## Notes

- Messages are sent with `parse_mode: "HTML"`; anything from the site must go through `escapeHtml` (`src/notify.ts`).
- The sidebar block "Заплановані на сьогодні технічні роботи" on the site is intentionally not parsed (fragile markup; outages are also published as news).
- Imports use `.js` extensions (NodeNext).
- Changes are spec-driven with OpenSpec: `openspec/specs/` holds current capability specs (`bot-menu`, `outage-history`), `openspec/changes/` holds in-flight changes and `archive/`. Use the `/opsx:*` commands (propose, apply, archive, sync, explore, update) rather than editing specs by hand.
- Adding a command or button: add `uk` and `ru` strings in `src/i18n.ts` (including the `commands` descriptions and menu labels), register it in `src/bot.ts`, and add a case to `scripts/check.ts`.
