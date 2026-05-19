# TeamspeakBot — Design Brief

This document captures the design decisions reached in the initial planning
discussion. It is intended as a handoff to a future Claude chat that will
begin implementation.

## Goal

Build a TeamSpeak 3 bot that joins channels as its own user and provides
features triggered from a web UI. First and primary feature is a
**soundboard**: a configurable grid of buttons that play sound files into
TeamSpeak when pressed. Future features include music streaming, TTS, and
webhook-driven announcements (e.g. RSS → TTS news alerts).

## Environment

- **TeamSpeak Server:** TeamSpeak 3, hosted on Windows Server 2019 inside the
  user's LAN.
- **Deployment target:** The bot and web app run on the **same Windows Server
  2019** as the TS server. LAN-only access; no public exposure.
- **Users:** The host plus a few trusted friends. Multi-user but small scale.

## High-level architecture

```
[Browser] ──HTTPS/LAN──> [TeamspeakBot.Web (.NET 8)] ──HTTP API──> [TS3AudioBot] ──TS3 protocol──> [TS3 Server]
                                │
                                ├── SQLite (users, layouts, sounds metadata, API keys, audit log)
                                ├── Sound files on disk
                                └── Inbound webhook endpoints (API-key authed)
```

Two long-running Windows services on the same host:

1. **TS3AudioBot** — existing open-source .NET bot
   (https://github.com/Splamy/TS3AudioBot). Handles the TS3 protocol, Opus
   encoding, and joining channels as a TS user. Exposes an HTTP API we
   control it through. We do **not** reimplement the TS3 protocol.
2. **TeamspeakBot.Web** — our project. ASP.NET Core (Blazor Server) app
   serving the UI, storing sound files and config, authenticating users and
   webhooks, and forwarding play commands to TS3AudioBot's HTTP API.

## Key design decisions (locked in with the user)

| Decision | Choice |
|----------|--------|
| TS version | TeamSpeak 3 |
| Audio engine | TS3AudioBot (don't build from scratch) |
| Web stack | .NET 8 / ASP.NET Core, **Blazor Server** for the UI |
| Auth | Local user accounts in SQLite, bcrypt/Argon2 password hashing, cookie auth |
| Concurrency model | **Interrupt** — newest button press stops the current sound and plays the new one |
| Storage | SQLite for metadata + config; sound files on disk under a configurable directory |
| Hosting | Single Windows Server 2019, both services run via `AddWindowsService()` or `nssm` |

## Future features the user mentioned

- **Music streaming** — TS3AudioBot already supports YouTube/SoundCloud/URLs;
  we only need to build a UI on top.
- **Text-to-speech** — Type text, bot speaks in channel. Candidate engines:
  Piper TTS (offline, free, good quality), eSpeak NG (offline, simpler),
  or cloud (Azure / OpenAI TTS).
- **Webhook-triggered announcements** — Inbound HTTP endpoints
  (API-key authed) that can play sounds or TTS. Use case: an RSS poller
  converts headlines to TTS and plays them in channel.

The architecture should treat a soundboard button press and a webhook
trigger as the **same event type** under the hood. Different auth, same
dispatch path.

## Proposed project structure

```
TeamspeakBot.sln
├── TeamspeakBot.Web/         # Blazor Server app — UI + REST/webhook endpoints
├── TeamspeakBot.Core/        # Domain models, services, business logic
├── TeamspeakBot.TsAudioBot/  # HTTP client wrapper around TS3AudioBot API
└── TeamspeakBot.Tests/       # xUnit tests
```

## Initial data model

- `User` (id, username, password_hash, role, created_at)
- `Sound` (id, name, file_path, duration_ms, tags, uploaded_by, created_at)
- `ButtonLayout` (id, name, owner_user_id, is_shared, rows, cols)
- `ButtonLayoutCell` (layout_id, row, col, sound_id, label, color)
- `ApiKey` (id, name, key_hash, scope, created_at, last_used_at) — for webhooks
- `AuditLog` (id, actor_type, actor_id, action, target, timestamp)

## TS3AudioBot integration notes

- TS3AudioBot exposes an HTTP API protected by basic auth (configurable
  user + token). Docs:
  https://github.com/Splamy/TS3AudioBot/wiki/WebAPI
- Commands are issued as URLs, e.g.
  `GET /api/bot/use/0/(/play/path/to/file.mp3)`.
- Implementation tasks:
  - Install + configure TS3AudioBot as a Windows service.
  - Configure it to auto-connect to the TS3 server and join a default
    channel (or follow a configured user).
  - Verify the play / stop / volume command set.
  - Wrap the API in `TeamspeakBot.TsAudioBot` with typed methods:
    `PlayAsync(path)`, `StopAsync()`, `SetVolumeAsync(level)`, etc.
- Interrupt behaviour: implement as `Stop` then `Play` against TS3AudioBot.

## MVP scope (Phase 1 — Soundboard)

1. Set up TS3AudioBot on the host; confirm it joins TS as a bot and plays a
   test sound via its HTTP API.
2. Scaffold the .NET 8 Blazor Server solution with the project structure
   above.
3. SQLite + EF Core; migrations for the initial schema.
4. Local auth: login page, password hashing, cookie auth, an admin account
   bootstrapped on first run.
5. Sound library page: upload (validate format with ffprobe), list, delete,
   tag.
6. Button layout editor: configurable grid (default 6×6, adjustable),
   drag-and-drop a sound onto a cell, custom label + colour.
7. Soundboard play page: click a button → `POST /api/play/{soundId}` →
   service calls TS3AudioBot → audio plays in channel.
8. Implement interrupt: each new play stops the current playback first.
9. Show "now playing" state in real time via SignalR/Blazor Server's
   built-in connection.
10. Run as a Windows service; document the install steps.

## Phase 2 (after MVP works)

- Music streaming UI (search, queue, skip) wrapping TS3AudioBot's media features.
- TTS service abstraction with a default engine (Piper TTS recommended for
  offline use); UI to type-and-speak; cache generated audio on disk.
- API key management UI; inbound webhook endpoints:
  - `POST /api/v1/triggers/play-sound` (by id or name)
  - `POST /api/v1/triggers/tts` (text payload)
- RSS poller as a hosted background service that periodically fetches feeds,
  generates TTS, and fires the same internal "play" dispatch path.

## Open questions / risks to validate during implementation

- **Exact TS3AudioBot API surface** — confirm command names and the
  recommended way to do "interrupt" (stop+play vs a single replace command).
- **ffmpeg/ffprobe dependency** — needed for format validation and duration
  metadata. Decide whether to bundle in the installer or require manual
  install.
- **Sound format support** — TS3AudioBot via ffmpeg handles most things;
  worth deciding which we expose in the upload UI (mp3, wav, ogg, flac,
  m4a likely fine).
- **HTTPS on LAN** — self-signed cert + manual trust, or plain HTTP behind a
  LAN-only firewall. For a small-friends LAN deployment, HTTP is probably
  acceptable; revisit if any auth-sensitive endpoint goes beyond the LAN.
- **"Sound wars"** — interrupt model means anyone can override anyone. Show
  a "now playing / triggered by" indicator, and consider a per-user cooldown
  later if it becomes annoying.
- **TS3AudioBot connects as one user** — multi-instance for true mixing is
  deferred. Interrupt model sidesteps this.

## Branch / repo state at handoff

- Repo: `lhatchy1/teamspeakbot`
- Development branch (from initial setup):
  `claude/teamspeak-design-discussion-xEOv3`
- At time of writing: only this `DESIGN_BRIEF.md` exists on the branch.
  No code has been written yet.

## Recommended first action for the implementing chat

Before writing any code: stand up TS3AudioBot on the Windows Server, get it
joining the TS server as a bot user, and verify a sound can be played via
its HTTP API using `curl` or similar. The whole project depends on that
working — confirm the foundation before building on it.
