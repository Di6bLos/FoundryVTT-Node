# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## What This Is

This is the source code for **Foundry Virtual Tabletop** (FoundryVTT), version 13 Build 351 — a Node.js application for hosting online tabletop RPGs. It is a proprietary, private package by Foundry Gaming LLC. No build system or test suite is bundled in this distribution.

## Running the Server

```bash
node main.js [options]
```

Common flags:
- `--dataPath=/path/to/data` — set the user data directory
- `--port=30000` — set the HTTP port
- `--world=<id>` — auto-launch a specific world
- `--adminPassword=<pw>` — set admin password
- `--debug` — run using unminified `server/` source instead of `dist/`

Requires **Node.js >=20.18.0 <23.0.0**.

## Architecture Overview

The codebase is split into three major layers:

### `common/` — Shared isomorphic code (server + client)
- **`abstract/`** — Core base classes: `DataModel` (schema validation, migration, serialization) and `Document` (persisted data model with `_id`, embedded collections, ownership). All game entities extend these.
- **`documents/`** — Base document definitions (Actor, Item, Scene, Token, etc.) shared between server and client.
- **`data/`** — Field types (`StringField`, `NumberField`, `EmbeddedCollectionField`, etc.) used to define model schemas declaratively.
- **`packages/`** — Manifest data models for worlds, systems, and modules.
- **`utils/`** — Pure utility functions: `helpers.mjs` (mergeObject, deepClone, etc.), `collection.mjs`, geometry, color, etc.
- **`primitives/`** — Prototype extensions for native JS types (Array, String, Number, Set, Math, Date).
- **`prosemirror/`** — ProseMirror rich-text editor integration and custom schema.
- **`constants.mjs`** — All CONST definitions (document types, permission levels, user roles, etc.).
- **`server.mjs`** — ESM entry point that exports everything in `common/` as a unified module.

### `client/` — Browser-side code (loaded in the browser, not Node.js)
- **`game.mjs`** — The singleton `Game` class. The global `game` object is the central hub for all client state (users, worlds, collections, socket, audio, etc.).
- **`documents/`** — Client-side document classes extending the common base documents, with UI methods, canvas integration, and collection management.
- **`canvas/`** — WebGL rendering via PixiJS. Organized into layers, placeables, groups, geometry, perception, animation, and workers.
- **`applications/`** — ApplicationV2 UI framework (new). Organized under `api/`, `forms/`, `sheets/`, `sidebar/`, `ux/`, `hud/`, `ui/`, `elements/`.
- **`appv1/`** — Legacy ApplicationV1 UI framework.
- **`helpers/`** — Client utilities: Hooks system, localization, socket interface, client settings, document index, interaction handlers.
- **`dice/`** — Dice rolling engine: `Roll` class, `parser.mjs` (PEG grammar), `terms/`, and Mersenne Twister RNG.
- **`audio/`** — Audio playback and management.
- **`av/`** — Audio/Video conferencing integration.
- **`client.mjs`** — Client-side entry point; sets up globals (`game`, `CONST`, `CONFIG`, `ui`, document classes).

### `dist/` — Minified server-side bundle (what runs in production)
- The actual server logic compiled/minified. Mirrors a `server/` directory structure.
- **`init.mjs`** — Server bootstrap: sets up paths, config, database, Express, license, UPnP, and launches the world.
- **`server/`** — Express HTTP server.
- **`database/`** — LevelDB-backed document storage.
- **`files/`** — File system and S3 storage abstraction.
- **`packages/`** — Server-side package (world/system/module) management.

### `public/` — Static assets served to clients
CSS, fonts, icons, sounds, language files, scripts, UI images, tours.

### `templates/` — Handlebars HTML templates
Server-rendered templates for all views: setup, sheets, sidebar, scene, journal, etc.

## Key Concepts

- **DataModel → Document hierarchy**: Everything is built on `DataModel` (schema + validation) extended by `Document` (adds persistence, `_id`, embedded collections). Client documents further extend with UI/canvas behavior.
- **`_module.mjs` pattern**: Each directory has a `_module.mjs` that re-exports all public symbols from that folder.
- **`_types.mjs` pattern**: JSDoc `@typedef` type declarations for TypeScript-aware tooling (no `.ts` source; types are JSDoc).
- **Socket communication**: Server↔Client state changes flow through Socket.IO. The client `SocketInterface` (`client/helpers/socket-interface.mjs`) handles CRUD operations over the socket.
- **Hooks**: `Hooks` (`client/helpers/hooks.mjs`) is the client-side event bus for all lifecycle events.
- **CONFIG object**: The global `CONFIG` object (`client/config.mjs`) registers document classes, canvas layers, status effects, and all configurable game parameters.
