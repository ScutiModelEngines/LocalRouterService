# LocalRouterService

Docker Compose stack for the LocalRouter model router. Built from `../LocalRouter`, with optional `ollama` and `bitnet` sidecars behind one published port `29656`.

## Agent instructions

This file is the one instruction file for every coding agent; `CLAUDE.md` only imports it (`@AGENTS.md`). Edit this file, never `CLAUDE.md`.

## Commands (from this folder)

- Start the router only: `docker compose up -d --build`
- With Ollama sidecar: `docker compose --profile ollama up -d --build`
- With bitnet.cpp sidecar: `docker compose --profile bitnet up -d --build`
- Both sidecars: `docker compose --profile ollama --profile bitnet up -d --build`
- Every CPU service: `docker compose --profile cpu up -d --build`
- With NVIDIA GPU: `docker compose -f docker-compose.yml -f docker-compose.gpu.yml --profile cpu --profile gpu up -d --build`
- Stop: `docker compose --profile cpu --profile gpu --profile bitnet down`

Copy `.env.example` to `.env` and edit before the first start. Health is `GET /health` on port `29656` without auth.

## Rules

- Only the router publishes a port: `${SERVICE_BIND:-0.0.0.0}:${SERVICE_PORT:-29656}:29656`. Never default or ship `127.0.0.1`; ServiceHub cannot reach loopback-only bindings.
- Every app service has `extra_hosts: ["host.docker.internal:host-gateway"]`.
- Four host kinds must work from the same files: server or PC, each with or without an NVIDIA GPU. A CPU service has its own profile plus `cpu`. A GPU service has its own profile plus `gpu`, and its device reservation goes in `docker-compose.gpu.yml`, never in `docker-compose.yml`, so a host without a GPU never fails to start. A GPU build's catalog file sets `requires.gpu` and `requires.vram_mb`.
- Ports come from the block `29600–29899` (other AI-related projects); `29656` is next free.
- `.env` holds only what no web UI can change: bind address, host port, image version. Do not add runtime settings here.
- No `.env` file may be committed or read by code; `.env.example` lists only boot values with defaults so `.env` is optional where possible.
