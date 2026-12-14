# client-telegram-airifica

<p align="center">
  <img src="docs/media/client-telegram-airifica-banner.svg" alt="client-telegram-airifica — Telegram control surface for Airifica" width="960"/>
</p>

<p align="center">
  <strong>Telegram-native control surface for Airifica trading and account workflows.</strong><br/>
  One-click linking · Alerts · Proposal cards · Positions and history · Runtime analytics
</p>

<p align="center">
  <img src="https://img.shields.io/badge/Node.js-23.x-43853D?logo=node.js" alt="Node.js"/>
  <img src="https://img.shields.io/badge/TypeScript-5.6-3178C6?logo=typescript" alt="TypeScript"/>
  <img src="https://img.shields.io/badge/Telegram-Bot_API-229ED9?logo=telegram" alt="Telegram"/>
  <img src="https://img.shields.io/badge/Airifica-Linked-0F172A" alt="Airifica"/>
  <img src="https://img.shields.io/badge/Build-tsup-111827" alt="tsup"/>
</p>

## Overview

Link a private Telegram chat to [Airifica Web](https://github.com/0xfunboy/airifica-web), review trade proposals and follow your positions from Telegram. The bot uses [client-airifica](https://github.com/0xfunboy/client-airifica) for wallet-linked account data, alerts and activity reporting.

## First conversation

Open the Telegram link generated in Airifica and start the bot in a private chat. If the link does not complete, send `/link CODE` with the code provided by Airifica. Use `/status` to check which wallet is linked.

| Command | What it shows or changes |
|---|---|
| `/account` | Account funds, P&L and the latest trade |
| `/positions` | Open Pacifica positions |
| `/history` | Recently executed trades |
| `/alerts` | Toggles trade alerts for this chat |
| `/chat` | Toggles conversational replies independently of alerts |
| `/unlink` | Disconnects this chat from Airifica |

The [Telegram client](src/telegramClient.ts) handles these commands and inline buttons in private chats. Proposal cards use Pacifica controls or a Jupiter handoff depending on the market.

## Features

| Area | Details |
|---|---|
| Linking | Deep-link wallet ↔ Telegram association with fallback code flow |
| Actions | Guided actions for chart, price, analysis, news, sentiment, volume, listings, and more |
| Proposal cards | Pacifica-native proposal controls and Jupiter handoff flows |
| Position control | Compact position panels, refresh actions, and close / partial-close controls |
| Alerts | Runtime-driven notifications for trade opens, closes, spot handoff, and execution status |
| Home panels | User-friendly home, positions, history, help, and settings panels |
| Runtime analytics | Command, action, and heartbeat tracking through internal runtime APIs |

## Architecture

```text
Telegram User
    │
    ▼
Telegram Bot API
    │
    ▼
client-telegram-airifica
  ├── long-poll update loop
  ├── command and callback router
  ├── proposal draft store
  ├── pending action input state
  └── internal API client
          │
          ▼
client-airifica runtime
  ├── link codes
  ├── positions / history / account data
  ├── alert outbox
  ├── runtime heartbeat
  └── wallet-scoped analytics
```

## Project Structure

```text
client-telegram-airifica/
├── src/
│   ├── index.ts
│   └── telegramClient.ts
├── docs/
│   ├── architecture.md
│   ├── operations.md
│   ├── setup.md
│   └── media/
├── .env.example
├── package.json
├── tsconfig.json
└── tsup.config.ts
```

## Requirements

- Node.js `23.x`
- `pnpm`
- a Telegram bot token from `@BotFather`
- a running `client-airifica` runtime exposing internal Telegram routes

## Quick Start

```bash
git clone git@github.com:0xfunboy/client-telegram-airifica.git
cd client-telegram-airifica
pnpm install
cp .env.example .env
pnpm build
```

This package expects a live Airifica runtime to exist behind `AIRI3_TELEGRAM_RUNTIME_BASE_URL`.

## Runtime Contract

The Telegram client expects these internal capabilities from `client-airifica`:

- link code creation and resolve
- chat status lookup
- positions / account / history endpoints
- alert outbox polling
- heartbeat endpoint
- analytics event endpoint

## Documentation

| Document | Description |
|---|---|
| [Setup](docs/setup.md) | Install, env setup, and start-up requirements |
| [Architecture](docs/architecture.md) | Runtime blocks, callback model, and state ownership |
| [Operations](docs/operations.md) | Production notes, health checks, and troubleshooting |

## License

Existing MIT permissions are preserved. See [LICENSING.md](LICENSING.md) for the terms applying to eligible original material.
