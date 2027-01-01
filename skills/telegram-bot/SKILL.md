---
name: telegram-bot
description: Build, host and automate Telegram bots in TypeScript (grammY) or Python (aiogram, python-telegram-bot) — BotFather setup, webhooks vs long polling, commands, deep links, keyboards, groups and channels, broadcasts and rate limits, AI bots that stream replies, Business bots, managed bots, guest mode, ephemeral messages and launching a Mini App. Use this skill whenever the user creates or edits a Telegram bot, asks about BotFather, a bot token, webhooks, getUpdates, bot commands, start parameters, mass messaging, posting to a channel on a schedule, a support or AI chat bot, or hosting a bot on Vercel, a VPS, Telegram Serverless (tgcloud) or another platform. Safety rule even without loading this skill. Never open, cat or print .env to debug a token (check variable names only with grep -o '^[A-Za-z_]*=' .env) and never write a real token into source files.
---

# Telegram bot

The Bot API changes every month or two (10.5 on 22 November 2026, still the latest on
1 January 2027). Before using any method or field you are not sure about, check
https://core.telegram.org/bots/api-changelog. Frameworks lag behind the API; when a framework has no wrapper yet, call the method through the framework's raw
API (`bot.api.raw.<method>` in grammY, a custom `TelegramMethod` in aiogram) instead of inventing
a wrapper that doesn't exist.

## Stack

| Language | Default | Notes |
|---|---|---|
| TypeScript | grammY | Node, Deno, Bun, edge; webhook adapters for most hosts |
| Python | aiogram 3 | async, routers, FSM; `python-telegram-bot` if the project already uses it |

On aiogram older than 3.33 recommend upgrading: 3.33 (19 November 2026) fixed three advisories,
including the bot token leaking into network error messages (GHSA-52j5-qrwv-2vf2) and
`CallbackData` values with a multi-character separator shifting into the next field.
Bot API 10.5 support: grammY 1.48, aiogram 3.34. A bot with several active usernames needs grammY
1.48.1, which matches commands addressed to any of them (`/start@second_name`).

Use what the project already has. Look up current setup in the framework docs rather than
writing boilerplate from memory.

## Telegram Serverless

Telegram can host a JavaScript bot, its database and its Mini App. **Read `references/serverless.md`
before offering it, and whenever the project has `tgcloud/` or `tgcloud.jsonc`**: there are no npm
packages, environment variables or secret store, and the webhook, token and deploy rules differ
from the sections below. Offer it for modest logic when the user has no hosting. Don't offer it for bots
that need a third-party API key, such as most AI bots.

## Setup

1. `@BotFather` → `/newbot`. The token goes into a backend env var (`BOT_TOKEN`), never into
   the repo, the Mini App bundle or a chat message. A leaked token is revoked in @BotFather.
   Claude never writes a real token into source, passes it inline in a command or reads `.env`
   to see it; code reads `process.env.BOT_TOKEN` / `os.environ["BOT_TOKEN"]`.
   **Debugging 401 / token errors without seeing the token:** list variable names only
   (`grep -o '^[A-Za-z_]*=' .env`), compare them with what the code reads, check that something
   loads `.env` (`dotenv`, `--env-file`, the host's env settings). If the value itself may be
   wrong, ask the user to call `getMe` with it in their own terminal or to revoke it in
   @BotFather and paste the new one into `.env` themselves.
2. Commands via `setMyCommands`: 1-32 characters, only lowercase English letters, digits and
   underscores (`/Start` or `/my-cmd` are rejected). Scope them per chat type and language if needed.
3. Mini App entry points: menu button, an inline button with `web_app`, a direct link
   `https://t.me/<bot>/<app>?startapp=<param>` or the main Mini App `https://t.me/<bot>?startapp`.

## Webhook or long polling

On Telegram Serverless skip this section: the platform owns the webhook.

- Local development: long polling. Production, including functions on Vercel or
  Cloudflare: webhook over HTTPS on port 443,
  80, 88 or 8443.
- `setWebhook` with a `secret_token` (1-256 chars of `A-Za-z0-9_-`); reject every request whose
  `X-Telegram-Bot-Api-Secret-Token` header doesn't match. Set `allowed_updates` to what the bot
  handles; add `pre_checkout_query` for payments and anything new you rely on, because some
  update types are not delivered unless listed.
- Acknowledge fast. In serverless functions, do slow work after replying or in a queue; Telegram retries
  when the webhook times out, which produces duplicates.
- Make handlers idempotent: key on `update_id` or on the business object (order id, charge id).
- `getUpdates` doesn't work while a webhook is set. It returns the earliest 100 unconfirmed
  updates; confirm with `offset = last update_id + 1`.

## Deep links and state

`https://t.me/<bot>?start=<value>`: up to 64 chars of `A-Za-z0-9_-`. Pass an opaque id and keep
state on the server; never put secrets or raw user ids in it. In Mini Apps the equivalent is
`startapp`, which arrives as `start_param`.

## Limits

Source: https://core.telegram.org/bots/faq (Telegram says the values may change).

- One chat: about 1 message per second (short bursts, then 429). A group: 20 per minute.
  Bulk: about 30 messages per second overall.
- Paid broadcasts (`allow_paid_broadcast`) go up to 1000 per second at 0.1 Stars per message
  above the free 30, from the bot's Stars balance. The FAQ and the API reference give different
  minimum balances; read the current text before promising numbers.
- On 429, wait `retry_after`. For broadcasts use a queue plus grammY `auto-retry` / throttler, or
  an aiogram middleware with backoff. Mark users who blocked the bot (403) and stop sending.
- A bot can't start a conversation. The user must message it first or add it to a group.

## Changes that older answers get wrong

- **Bots and other bots.** Since Bot API 10.0 bots can see certain messages from other bots in
  groups, and bots can message each other by username when both enabled bot-to-bot
  communication. Don't assume bot messages are invisible; filter `from.is_bot` if you must
  ignore them. Group bots still default to privacy mode.
- **Streaming AI replies.** `sendMessageDraft` (all bots since 9.5) shows a draft that lives about
  30 seconds. Stream into it with the same non-zero `draft_id`, then send the final text with
  `sendMessage`, or the answer disappears. Empty text shows "Thinking…"; `can_stop` lets the user
  stop generation and you receive `stopped_message_generation`. Rich formatting:
  `sendRichMessage` / `sendRichMessageDraft` (10.1).
- **Ephemeral messages** (visible to one user in a group): introduced in 10.2 with
  `receiver_user_id` and `callback_query_id`; in **10.3 these were replaced** by
  `ephemeral_message_parameters`. Use the 10.3 shape. Since 10.4 `receiver_user_id` and
  `chat_id` are optional: pass only `callback_query_id` to reply ephemerally to a button press
  in any chat except channel direct messages.
- **HTML widgets** (10.4): `sendWidget` puts a small sandboxed app into a message, with requests
  to the bot and Telegram's TON wallet. Since 13 November 2026 general bots get
  `INPUT_MEDIA_WIDGET_NOT_ALLOWED` in production; only the test server works. See
  `telegram-ton/references/widgets.md` before building one.
- **Bot settings by API** (10.5): `setMySettings` changes what used to be BotFather-only:
  inline mode and its placeholder, privacy mode (`can_read_all_group_messages`), adding to groups,
  bot-to-bot communication, topics in private chats (`has_topics_enabled`,
  `allows_users_to_create_topics`, `has_topic_sidebar`) and `callback_query_mode`. Settings not
  passed stay unchanged. **Enabling topics in private chats adds a non-refundable 15% fee on every
  Stars purchase in the bot while it stays on** (Developer Terms 6.2.6): tell the user before
  turning it on in a bot that sells anything.
- **`getMe` returns `BotFullInfo`** (10.5), not `User`. The bot-only fields (`can_join_groups`,
  `supports_inline_queries`, `has_main_web_app` and others) moved there and `User` no longer has
  them; new: `active_usernames`. Code typed as `User` for `getMe` / aiogram `bot.me()` needs the
  new type. A self-hosted Local Bot API Server must be 10.5+ for aiogram 3.34 `getMe`.
- **Other 10.5 changes:** a bot owner can invite up to 10 users to the bot's private chats with
  `t.me/botinvite/<bot_username>` (the bot may then message them; `WriteAccessAllowed.inviter`);
  expandable block quotes carry `blocks` instead of `text`.
- **Other 10.4 additions:** `getUniqueGift`, `deleteBusinessAccountGift`, message entities
  `ton_address` and `bank_card_number`, `StoryAreaPosition` renamed to `AreaPosition`; Premium
  users can give up to 2 of their bots a second username ending in `agent`, `ai`, `app`, `game`
  or `gay`.
- **Polls.** `correct_option_id` became `correct_option_ids` (9.6); quizzes may now have several
  correct answers and accept `allows_multiple_answers`. Options are `InputPollOption` objects.
- **Guest mode** (10.0): a bot can answer in chats it isn't a member of via
  `guest_message` updates and `answerGuestQuery`.
- **Managed bots** (9.6): a manager bot can create bots for users
  (`https://t.me/newbot/<manager>/<suggested_username>`), receive `managed_bot` updates and
  fetch or rotate their tokens with `getManagedBotToken` / `replaceManagedBotToken`. Treat those
  tokens like your own: encrypted at rest, never logged.
- **Business bots** (9.0+, no Premium needed since 10.0): act for a business account through
  `business_connection_id`; check `BusinessBotRights` before each action instead of assuming.
- Paid subscriptions now produce `subscription` updates (`BotSubscriptionUpdated`, 10.2).

## Automation

- **Posting to a channel:** add the bot as an admin with post rights; send to `@channelname`
  or the numeric id. Schedule with a cron on your side (Vercel Cron, a worker, APScheduler);
  the Bot API has no scheduled sending.
- **Suggested and paid posts** (9.2): paid posts must not be deleted for 24 hours or the payment
  is lost.
- **Userbots** (MTProto via Telethon, Pyrogram, GramJS) act as a real account. They break no
  Bot API rules but are easy to get banned for spam, need the user's phone login and session
  string (a full account credential). Prefer a bot; if the user insists, warn them and keep the
  session out of the repo.

## Payments and wallets

Stars and digital goods: `telegram-payments`. TON, wallets, jettons: `telegram-ton`. Never
fulfil an order from a client-side callback. To bind a bot user to a wallet, validate `initData`
in the Mini App and verify `ton_proof`; never trust a bare address.

## Before launch

- [ ] Token only in env; `.env` git-ignored; `.env.example` has placeholders.
- [ ] Webhook secret verified; `allowed_updates` set; handlers idempotent.
- [ ] Errors go to a log, not verbatim to users; `/start` handles missing and unknown params.
- [ ] Tested in a private chat, a group, and with a user who blocked the bot.
- [ ] Broadcasts throttled and resumable. See `telegram-launch` for the full checklist.
