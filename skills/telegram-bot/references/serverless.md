# Telegram Serverless

Sources: https://core.telegram.org/bots/serverless and the SDK reference shipped with CLI 0.3.0,
checked 1 January 2027. It is young and changes fast: read "Recent changes" on the page before
building. The Bot API changelog doesn't mention it, so older answers don't know about it.

Telegram hosts the bot itself: update handlers, an SQLite database, a Mini App's static files and
its backend endpoints, background tasks and cron schedules. No server, webhook or TLS to set up.

A project that has `tgcloud/` or `tgcloud.jsonc` already runs here: follow this file instead of the
general webhook, token and hosting advice in the other skills.

## When it fits

| Situation | Choose |
|---|---|
| New JavaScript bot or Mini App with modest logic, no wish to run a server | Serverless |
| Backend in Python | your own hosting |
| Needs npm packages on the backend (grammY, `@ton/*`, an ORM, an AI SDK) | your own hosting |
| Needs a third-party API key (AI provider, card provider) | your own hosting, see "Secrets" |
| Receives webhooks from other services (card provider, TON Center) | your own hosting: endpoints accept calls only from the bot's Mini App |
| Existing bot that works on its own webhook | leave it, unless the user wants to move |

Say this trade-off before choosing. The page gives no prices, no run-time limit and no overall
quotas; don't promise any. It doesn't mention TypeScript for `tgcloud/` or a crypto API in the
runtime. If the product depends on one of them (for example `ton_proof` needs signature checks),
have the user try a small probe on a separate test bot before committing to the platform.

**Moving an existing bot:** the first deploy points the webhook at the platform, and the old server
stops receiving updates. Agree on the moment with the user and keep a way back.

## Shape of a project

Only `.js` inside `tgcloud/` is deployed as code. The front end lives next to it, is built separately
and may use npm packages and TypeScript as usual; its build folder is uploaded as static files.

```
tgcloud/
  handlers/message.js            one file per update type, flat
  handlers/pre_checkout_query.js
  endpoints/getProfile.js        called by the Mini App, flat
  tasks/sendReminder.js          background work, flat
  lib/                           shared code, subfolders allowed
  schema.js                      database tables
tgcloud.jsonc                    "static" (front-end build folder) and "schedules"
```

```js
// tgcloud/schema.js
import { table, integer, text } from 'sdk/db';

export const users = table('users', {
  id: integer('id').primaryKey(), // Telegram user id
  lang: text('lang'),
});

export const payments = table('payments', {
  chargeId: text('charge_id').primaryKey(), // one row per payment, so nothing is granted twice
  userId: integer('user_id').notNull(),
});
```

```js
// tgcloud/handlers/message.js
import { api, db } from 'sdk';
import { users } from '../schema.js';

export default async function (message, ctx) {
  if (!message.from) return;
  await db.insert(users).values({ id: message.from.id }).onConflictDoNothing().run();
  await api.sendMessage({ chat_id: message.chat.id, text: 'Hi!' });
}
```

```js
// tgcloud/endpoints/getProfile.js
import { db, EndpointError } from 'sdk';
import { eq } from 'sdk/db';
import { users } from '../schema.js';

export default async function (input, ctx) {
  const user = await db.select().from(users).where(eq(users.id, ctx.initData.user.id)).get();
  if (!user) throw new EndpointError('Not found', { code: 'NO_PROFILE' });
  return user;
}
```

The Mini App calls it through `telegram-web-app.js`:

```js
Telegram.WebApp.Serverless.call('getProfile', {}, (err, profile) => {
  if (err) return showError(err.parameters?.code ?? err.type); // ENDPOINT_ERROR, UNAUTHORIZED, ...
  render(profile);
});
```

## Rules generic code gets wrong

- **In `tgcloud/` you can import only `sdk`, its submodules (`sdk/db`) and your own files.** No npm
  packages, Node built-ins, `Buffer` or `setTimeout`. Relative imports need the `.js` extension and
  can't leave `tgcloud/`.
- **A handler gets the unwrapped payload** (`Message`, `CallbackQuery`), not the `Update`; the raw
  update is `ctx.update`. An update type without a handler file is ignored, so Stars need both
  `handlers/pre_checkout_query.js` and `successful_payment` handling in `handlers/message.js`.
- **`ctx.initData` in an endpoint is already verified**; a call without valid init data gets 401
  before your code runs. Take the user from there, never from `input`.
- **`api` returns the bare result** and throws `BotApiError` (`code`, `description`,
  `parameters.retry_after`).
- **The query builder is close to Drizzle, but there are no foreign keys**: `.references()` throws.
  Every query is async, always `await`.
- **Tasks run at most once, with no retries.** You can schedule one up to 24 hours ahead, one run can
  enqueue at most 10, and a waiting task can't be cancelled. Don't make a task the only record that
  a paid order must be delivered: keep the order state in a table and sweep unfinished orders from a
  schedule.
- **Broadcasts:** send one batch per run, save the position in a table, then enqueue the next run; on
  429 use `retry_after` as its `delay`. An uncaught error ends the chain, so a schedule should restart a
  broadcast that stopped.
- **Cron is in UTC**, missed ticks are skipped, and schedules can't be created from code.
- **`cache` may drop values; `kv` keeps them.** Both have atomic `incr`, `add` and `compareAndSwap`; use
  `kv` for a counter or lock you can't lose. Orders, balances and charge ids go into a table.
- `fetch` reads responses as text and caps them at 30 MB.
- **The platform owns the webhook.** For this bot never call `setWebhook` or `deleteWebhook` and never
  run `getUpdates` polling, from anywhere. For experiments use a separate test bot.

## Usual checks that don't apply here

The platform handles the webhook address and its secret, `allowed_updates` (taken from the handler
files), the bot token and the `initData` signature. Don't report them as missing, and never add the
bot token or your own HMAC check to satisfy a checklist. The page doesn't say how old `initData`
may be: for sensitive actions compare `ctx.initData.auth_date` with the current time.

Still required: handlers that do nothing twice (key on `ctx.update.update_id` or the charge id), an
answer to `pre_checkout_query` within 10 seconds, and handling of 429 and 403.

## Secrets

The bot token isn't needed: `api` is already authorised. For any other key the documentation names
**no secret store and no environment variables**. Don't solve that by writing the key into a module:
it would land in the repository and in every `tgcloud pull`. Tell the user about the gap and
re-check the page. If nothing has changed, host the bot on their own backend. Don't split a bot by
letting a handler call that backend: without a secret the handler can't prove who it is. A Mini App can
be split, because its front end sends raw `initData`, which the user's backend validates itself.

## Who runs what

The user turns Serverless on in @BotFather (bot → Serverless), creates the project as the page
describes and links the bot with `tgcloud login` in their own terminal. The CLI access token is a
credential separate from the bot token: never ask for it, print it or read `.tgcloud/`, where it
is stored. Before the first commit check that `.tgcloud/` is in `.gitignore`.

**Claude may run only `tgcloud status` and `tgcloud diff`.** They work offline and compare the folder
with the cloud as of the last push, pull or fetch. Every other `tgcloud` command, including
`package.json` scripts that wrap one (such as `deploy`), is run by the user:

- `tgcloud push` deploys to the live bot. A full push also **removes deployed modules that are missing
  from the folder**, so a push from an incomplete copy deletes live handlers. It never builds the
  front end: build first.
- `tgcloud migrate` changes the live database; `migrate --dry-run` only prints the plan.
- `tgcloud run` executes local code **against the real database and Bot API**: a test run can message
  real users.
- `tgcloud pull` overwrites local files with the deployed version; commit first.
- `tgcloud fetch` refreshes what `status` compares with, and `tgcloud webhook` shows the webhook state.
  Neither changes anything; `tgcloud webhook sync` does.

Leave `push --force` (overwrites a teammate's deploy), `migrate --yes` (accepts every drop) and
`webhook sync --drop-pending` (discards waiting updates) out of the commands you hand over, unless the
user asked for that effect and you have said what will be lost.

**Order of a release:** build the front end; if `schema.js` changed, push that file alone, then
`migrate --dry-run` and `migrate`; then a full push. New code never meets an old database this way.
For a drop it is the other way round: first deploy code that no longer uses the column, then migrate.

**Dropping a table or column deletes its data for good.** Removing it from `schema.js` drops nothing;
`.deprecated('reason')` followed by `migrate` does. Show the user the `--dry-run` plan and get a clear
yes first.

**Before launch** the user runs `fetch`, then `status` (nothing left to deploy), `migrate --dry-run`
(nothing pending) and `webhook` (in sync), and pastes the output.
