# riserbot-contracts

[English](README.md) | 繁體中文

RiserBot 所有訊息的 JSON Schema（draft 2020-12）。這裡是協定的唯一來源：Pi 的 UI、Pi 的後端、桌面端都照這些檔案實作。

## Schema

| 檔案 | 訊息 | 使用者 |
|---|---|---|
| [`ipc.schema.json`](ipc.schema.json) | UI 連線：分行格式、交握、設定、網路、配對 | frontend、backend |
| [`agent.schema.json`](agent.schema.json) | 桌面端通道（`ws://<pi>:8000/ws/agent`）：交握、電腦狀態、控制指令 | backend、desktop |
| [`pc.schema.json`](pc.schema.json) | `pc.*`：UI 看到的電腦狀態與控制 | frontend、backend |
| [`launcher.schema.json`](launcher.schema.json) | 快速啟動：`launcher.catalog`、`app.launch` | frontend、backend、desktop |
| [`pomodoro.schema.json`](pomodoro.schema.json) | `pomodoro.*` | frontend、backend |
| [`weather.schema.json`](weather.schema.json) | `weather.*` | frontend、backend |
| [`calendar.schema.json`](calendar.schema.json) | `calendar.events` | frontend、backend |
| [`todo.schema.json`](todo.schema.json) | `todo.list` | frontend、backend、desktop |
| [`media.schema.json`](media.schema.json) | `media.state`、`media.control`（UI 端）；`media.now` / `media.art` / `media.control` 在 `agent.schema.json` | frontend、backend、desktop |
| [`module.schema.json`](module.schema.json) | `module.*`：擴充模組 | frontend、backend |

「使用者」是訊息兩端的 repo；`title` 標示 DRAFT 的 schema 不一定已經全部實作。

## 使用這個 repo 的專案

都以 git submodule 掛在 `external/contracts`：

- [riserbot-frontend](https://github.com/the-riser-bot/riserbot-frontend)：Pi UI（Qt 6 QML）
- [riserbot-backend](https://github.com/the-riser-bot/riserbot-backend)：riserbotd（C + Mongoose）
- [riserbot-desktop](https://github.com/the-riser-bot/riserbot-desktop)：桌面端（C++ / Qt 6）

## 修改協定

1. 先在這裡改 schema 並 commit。
2. 在每個用到該訊息的 repo 更新 submodule，再實作：
   ```bash
   git submodule update --remote external/contracts
   git add external/contracts
   ```

schema 裡提到的 `plan.md` 指[架構文件](https://the-riser-bot.github.io/riserbot-doc/zh_TW/dev/architecture/)。
