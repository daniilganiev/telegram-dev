# Changelog

## 0.3.5 — 2027-01-01
- Telegram Serverless: the other skills, the audit and the security reviewer now know which usual
  checks the platform does itself, so they don't ask for a webhook secret or a bot token in the code.
- Clear limits on `tgcloud`: Claude runs only `status` and `diff`; commands that touch the live bot,
  its users or its database are the user's. Warnings before dropping tables and before moving a bot.
- `.tgcloud/` (CLI access token) added to the files Claude never reads and the audit looks for.
- `serverless.md`: sample schema, release order, resumable broadcasts, and when a product can't live
  there (third-party API keys, webhooks from other services).
- `initData` samples: malformed input now returns "invalid" instead of raising an error (TypeScript
  and Python). A forged `hash` was never accepted.
- `deploy-testnet` warns that `--secure false` keeps the wallet phrase as plain text.
- README and PRIVACY: Claude may also read the mainnet TON Center API when you ask about a mainnet
  address. Agents find the plugin's checklists by absolute path.

## 0.3.4 — 2027-01-01
- New `telegram-bot/references/serverless.md`: Telegram Serverless, Telegram's own hosting for bots
  and Mini Apps. When it fits, what ordinary Node code gets wrong there, and which commands act on
  the live bot.
- Mini Apps: the tma.js quick start is rewritten for `@tma.js/sdk` 4.0 (the old one used a removed
  method), with the breaking changes from 3.x. `initData` checks with `@tma.js/init-data` 4.x;
  `@telegram-apps/init-data-node` is deprecated.
- TON payments: TON Center webhooks with signature checks, and self-hosted processors from the TON
  docs. TON Pay is no longer recommended: its page left the TON docs.
- Fixed two dead links to the TON docs and the moved Tolk pages.
- Acton 1.3.0, grammY 1.48.1, TON Connect SDK 5.1.2, no libraries in `StateInit` since TON global
  version 18. Widgets: re-checked, still closed in production.
- README: install from the Claude directory.

## 0.3.3 — 2026-12-23
- Removed the command that installed TON's official agent skills from another repository
  (directory review). The Acton cheatsheet now links to that repository instead.

## 0.3.2 — 2026-12-08
- Display name is now "Telegram Dev by daniilganiev" so it is clear who makes the plugin
  (directory brand rule). The plugin name `telegram-dev` is unchanged.
- Removed `documentationUrl` and `supportUrl` from `plugin.json` (not plugin fields; the
  homepage links to both).
- Bot API 10.5: `setMySettings` (settings that were BotFather-only), `getMe` returns
  `BotFullInfo`, bot invite links, block quotes with `blocks`.
- Payments: the 15% non-refundable fee on Stars purchases while topics in private chats are
  enabled (Developer Terms 6.2.6), in `telegram-payments` and `telegram-bot`.
- aiogram 3.33 security fixes (token in network errors) and framework versions with 10.5.
- TON Connect UI 6.x: redesigned modal, `withSecondaryButton`, `isCompact`; SDK 5.0.2 restore fix.
- Widgets: re-checked, still closed in production.

## 0.3.1 — 2026-11-15
- Removed hooks and the Node scripts in `scripts/` (directory rules). Their checks are now rules
  in the skills: no secrets in source or commands, no reading `.env`/`wallets.toml`, no
  transactions or faucet requests from Claude, `acton build` after `.tolk` edits.
- Removed `.gitattributes`.
- Bot API 10.4: new `telegram-ton/references/widgets.md` (HTML widgets with Telegram's TON wallet,
  blocked for general bots in production since 13 November 2026; the Stars rule still applies),
  10.4 changes in `telegram-bot` (ephemeral replies to callbacks in any chat, other additions).
- TON Connect UI 3.1 / 5.0: typed errors and `error.name` in the troubleshooting reference.
- Safety rules also in the skill descriptions (always in context) and in the three agents;
  `telegram-bot` explains how to debug token errors without opening `.env`.
- README: eval numbers from the run with the same environment for both sides (1.00 vs 0.70).

## 0.3.0 — 2026-10-07
- Renamed to `telegram-dev`: Telegram first, TON only where it meets Telegram.
- Removed the bundled `@ton/mcp` server, the `toncenter_api_key` setting and the MCP send
  guard. Chain reading now goes through the public TON Center API (`chain-reading.md`).
- Skills regrouped: `telegram-dev` (was `ton-product-builder`), `telegram-payments` (was
  `telegram-stars-payments`), `telegram-ton` (merges `ton-payments`, `ton-tokens-nft`,
  `ton-chain-inspector`, `tolk-contracts` as references), new `telegram-launch`.
- Python alongside TypeScript: aiogram in `telegram-bot` and `telegram-payments`, Python
  `initData` validation, `new-bot` takes `ts` or `py`.
- Bot API 9.4–10.3 changes: bot-to-bot visibility, `sendMessageDraft` lifetime, ephemeral
  messages in their 10.3 shape, `correct_option_ids`, managed bots, guest mode, Business bots
  without Premium, subscription updates, paid media up to 25000 Stars, Mini App cross-origin
  restriction.
- New commands `add-payments` and `add-ton-connect`; `new-mini-app` works with or without TON.
- `payments-reviewer` became `telegram-security-reviewer` and also covers the bot and Mini App.
- `initData` reference fixed: `signature` stays in the HMAC data-check-string; byte-order sort.
- Evals and hook tests moved out of the published plugin (kept by the author).
- Privacy policy (PRIVACY.md).
- Claude never sends transactions: the hook blocks `acton script --net` (testnet and mainnet),
  mainnet commands and faucet requests; `deploy-testnet` hands the broadcast command to the user.
- README examples, SECURITY.md.
- Acton flows checked on Acton 1.2.1 in WSL: deploy script path is `contracts/scripts/deploy.tolk`
  (was `scripts/deploy.tolk`); `after-tolk-edit` now runs `acton build` through WSL on Windows.

## 0.2.0 — 2026-10-07
- New skills: `telegram-bot`, `telegram-stars-payments`, `ton-payments`, `ton-tokens-nft`,
  `ton-chain-inspector`.
- New commands: `new-bot`, `audit-project`.
- New agents: `payments-reviewer`, `tolk-test-writer`.
- New references: `ton_proof` auth, Mini App platform notes, Acton cheatsheet, test recipes.
- Hooks: block secret-printing commands and secret writes into source files; always ask
  before broadcasting transactions or touching wallet keys through the MCP server.
- TON Center key is now a plugin setting (`toncenter_api_key`, stored securely) instead of
  being read from the user's environment.
- Hook tests.
- Content re-checked against the original docs (TON, Acton, Telegram) instead of summaries:
  `ton_proof` verification details, jetton and Gram payment processing, finality model, real
  Tolk syntax and version notes, official TON security guide, TON Connect troubleshooting,
  Bot API limits.
- Stars rule made explicit: digital goods inside Telegram must use Stars; crypto is not allowed
  for them. `ton-payments` is scoped accordingly.
- Acton notes: native Windows unsupported (WSL only); `acton verify` is testnet-only.
- MCP server isolated: wallet registry moved to the plugin data folder and `MNEMONIC` /
  `PRIVATE_KEY` blanked so keys are never inherited from the shell.
- `SOURCES.md` added.

## 0.1.0 — 2026-09-28
- Initial release: orchestrator, Tolk/Acton and Mini App skills, `deploy-testnet` and
  `new-mini-app` commands, security reviewer agent, mainnet/secret guard hooks,
  official `@ton/mcp` pinned to 0.1.15-alpha.23 on testnet.
