# Telegram Serverless

Sources: https://core.telegram.org/bots/serverless and the SDK reference shipped with CLI 0.3.0,
checked 1 January 2027. It is young and changes fast: read the page's "Recent changes" before building. It isn't announced in the
Bot API changelog, so older answers don't know about it.

Telegram hosts the bot itself: update handlers, an SQLite database, a Mini App's static files and
its backend endpoints, background tasks and cron schedules. No server, webhook or TLS to set up.

## When it fits

| Situation | Choose |
|---|---|
| New JavaScript bot or Mini App with modest logic, no wish to run a server | Serverless |
| Backend in Python | your own hosting |
| Needs npm packages at run time (grammY, `@ton/*`, an ORM, an AI SDK) | your own hosting |
| Needs a third-party API key (AI provider, card provider) | your own hosting, see "Secrets" below |
| Existing bot that works on its own webhook | leave it, unless the user wants to move |

Say this trade-off before choosing. The page gives no prices, no run-time limit and no overall
quotas; don't promise any. It also doesn't mention a crypto API in the runtime, so test that
first if the product must verify signatures itself (`ton_proof`, provider webhooks).

## Shape of a project

Everything deployed is `.js` inside `tgcloud/`; the front end lives next to it.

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
// tgcloud/handlers/message.js
import { api, db } from 'sdk';
import { users } from '../schema.js';

export default async function (message, ctx) {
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

The Mini App calls it with `Telegram.WebApp.Serverless.call('getProfile', {}, callback)`.

## Rules generic code gets wrong

- **Only `sdk` and your own files can be imported.** No npm packages, Node built-ins, `Buffer` or
  `setTimeout`. Relative imports need the `.js` extension and can't leave `tgcloud/`.
- **A handler gets the unwrapped payload** (`Message`, `CallbackQuery`), not the `Update`; the raw
  update is `ctx.update`. An update type without a handler file is ignored, so Stars need both
  `handlers/pre_checkout_query.js` and `successful_payment` handling in `handlers/message.js`.
- **`ctx.initData` in an endpoint is already verified**; a call without valid init data gets 401
  before your code runs. Take the user from there, never from `input`.
- **`api` returns the bare result** and throws `BotApiError` (`code`, `description`,
  `parameters.retry_after`).
- **The database has no foreign keys**: `.references()` throws. Every query is async, always `await`.
- **Tasks run at most once, with no retries** and can be delayed up to 24 hours. They can't be
  listed one by one or cancelled; one run can enqueue at most 10. For a retry or a long broadcast the task enqueues itself with its
  progress in `input`. Don't make a task the only record that a paid order must be delivered: keep
  the order state in the database and sweep unfinished orders from a schedule.
- **Cron is in UTC**, missed ticks are skipped, and schedules can't be created from code.
- **`cache` may drop values; `kv` keeps them.** Orders, balances and charge ids go into a table with
  a unique column. Use `incr`, `add` and `compareAndSwap` for counters and locks.
- `fetch` reads responses as text and caps them at 30 MB.
- The platform manages the webhook. Don't call `setWebhook` for the same bot from another server.

## Secrets

The bot token isn't needed: `api` is already authorised. For any other key the documentation names
**no secret store and no environment variables**. Don't solve that by writing the key into a module:
it would land in the repository and in every `tgcloud pull`. Tell the user about the gap, re-check
the page, and if nothing has changed keep the code that needs the key on their own backend.

## Who runs what

The user turns Serverless on in @BotFather (bot → Serverless), creates the project as the page
describes and links the bot with `tgcloud login` in their own terminal. The CLI access token is a
credential separate from the bot token: never ask for it, print it or read `.tgcloud/`.

`tgcloud status` and `tgcloud diff` work offline and are safe for Claude to run. Hand these to the
user instead, because they act on the live bot:

- `tgcloud push` deploys, and removes deployed modules missing from the folder. It never builds the
  front end: build first. `--force` overwrites a teammate's deploy.
- `tgcloud migrate` changes the database; `--dry-run` shows the plan, `--yes` also accepts drops.
- `tgcloud run` executes local code **against the real database and Bot API**: a test run can
  message real users.
- `tgcloud webhook sync` points the bot's webhook at the platform; `--drop-pending` discards updates.

Deleting a table or column from `schema.js` doesn't drop it: mark it `.deprecated('reason')`, then
migrate.
