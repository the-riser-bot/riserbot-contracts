# riserbot-contracts

[English](README.md) | [繁體中文](README.zh-TW.md)

JSON Schemas (draft 2020-12) for every message RiserBot sends. This is the single source of the protocol: the Pi UI, the Pi backend and the desktop agent all implement from these files.

## Schemas

| File | Messages | Used by |
|---|---|---|
| [`ipc.schema.json`](ipc.schema.json) | UI link: framing, handshake, config, network, pairing | frontend, backend |
| [`agent.schema.json`](agent.schema.json) | Desktop agent channel (`ws://<pi>:8000/ws/agent`): handshake, PC status, control commands | backend, desktop |
| [`pc.schema.json`](pc.schema.json) | `pc.*`: PC status and control as the UI sees it | frontend, backend |
| [`launcher.schema.json`](launcher.schema.json) | Quick launch: `launcher.catalog`, `app.launch` | frontend, backend, desktop |
| [`pomodoro.schema.json`](pomodoro.schema.json) | `pomodoro.*` | frontend, backend |
| [`weather.schema.json`](weather.schema.json) | `weather.*` | frontend, backend |
| [`calendar.schema.json`](calendar.schema.json) | `calendar.events` | frontend, backend |
| [`todo.schema.json`](todo.schema.json) | `todo.list` | frontend, backend, desktop |
| [`media.schema.json`](media.schema.json) | `media.state`, `media.control` (UI side); `media.now` / `media.art` / `media.control` are in `agent.schema.json` | frontend, backend, desktop |
| [`module.schema.json`](module.schema.json) | `module.*`: expansion modules | frontend, backend |

"Used by" is the two ends the message travels between; a schema marked DRAFT in its `title` may not be fully implemented yet.

## Repos that use this one

Each mounts it as the git submodule `external/contracts`:

- [riserbot-frontend](https://github.com/the-riser-bot/riserbot-frontend): Pi UI (Qt 6 QML)
- [riserbot-backend](https://github.com/the-riser-bot/riserbot-backend): riserbotd (C + Mongoose)
- [riserbot-desktop](https://github.com/the-riser-bot/riserbot-desktop): desktop agent (C++ / Qt 6)

## Changing the protocol

1. Edit the schema here first and commit.
2. In each repo that uses the message, update the submodule and implement the change:
   ```bash
   git submodule update --remote external/contracts
   git add external/contracts
   ```

References to `plan.md` inside the schemas mean the [architecture docs](https://the-riser-bot.github.io/riserbot-doc/dev/architecture/).
