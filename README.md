# OpenClaw gateways

This repo shows how two local OpenClaw gateways are started. It does not include tokens, phone numbers, chat history, or the gateway images.

Project1 is the personal gateway. Project2 is the shop gateway. The shop app itself is [ai-business-operations](https://github.com/mharoonkhan326-ship-it/ai-business-operations).

## What is not here

The images `project1:latest` and `project2:latest` are built on the computer that runs them. Copy `.env.example` to `project1/.env` and `project2/.env`, then put a real token only in those local files.

## Start

From each folder, after the image exists and `.env` is filled in:

```powershell
docker compose up -d
```

Project1 publishes the gateway on port 18789. Project2 publishes it on port 18889 so both can run at the same time.

## GitHub check

[`.github/workflows/ci.yml`](.github/workflows/ci.yml) runs `docker compose config`. That checks the files are valid. It does not start a gateway and it does not read a real token.
