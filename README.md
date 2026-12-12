# GameKit

Reusable framework for real-time, turn-based duelling games. One deployment runs
one game; GameKit owns the parts that are the same everywhere — rooms,
matchmaking, clocks, reconnects, bots, accounts, Elo, the SignalR transport and
the React connection shell — and the game module supplies only its rules and its
views.

This repository is the framework home. [Tug of War](https://github.com/nitsuboy/tug-of-war)
is the reference implementation and consumes GameKit as a git submodule.

## Layout

```
server/
  GameKit.Domain/   IGameEngine, GamePhase, TurnMode, GameStep, Seat, Elo
  GameKit.Server/   Rooms, matchmaking, accounts, auth, guards, EF Core, base hub
web/
  src/kit/          Connection/identity hook, i18n base, account UI, countdown
docs/
  adding-a-game.md  How to build another game on top of GameKit
```

## What a game provides

- A pure `IGameEngine` implementation (simultaneous or alternating turns).
- An `IGameModule` describing how engines are created and how state and steps
  become per-seat wire DTOs.
- A hub deriving from `GameHubBase<THub>` with one method per game action.
- React components and game strings that consume `web/src/kit`.

See [`docs/adding-a-game.md`](docs/adding-a-game.md) for the full walkthrough.

## Build

```bash
# Server
dotnet build server/GameKit.slnx

# Web kit type-check
cd web && npm install && npm run typecheck
```

GameKit targets .NET 10 and the ASP.NET Core runtime. The web kit is plain
TypeScript/React source with no bundler of its own; the consuming app bundles it.

## License

MIT — see [LICENSE](LICENSE).
