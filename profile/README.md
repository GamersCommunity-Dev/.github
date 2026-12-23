<p align="center"><img src="logo.png" alt="GamersCommunity" width="160"></p>

<h1 align="center">GamersCommunity</h1>

<p align="center">A social platform for gamers: friends, chat, guilds and teams, player sheets and group finder, with each game plugged in as its own module.</p>

## Platform and games

| Repository | Role | CI | Integration | Deploy | Latest tag |
|---|---|---|---|---|---|
| [**Platform**](https://github.com/GamersCommunity-Dev/Platform) | Web shell and social services | [![CI](https://github.com/GamersCommunity-Dev/Platform/actions/workflows/ci.yml/badge.svg?branch=main)](https://github.com/GamersCommunity-Dev/Platform/actions/workflows/ci.yml) | [![Integration](https://github.com/GamersCommunity-Dev/Platform/actions/workflows/integration.yml/badge.svg?branch=main)](https://github.com/GamersCommunity-Dev/Platform/actions/workflows/integration.yml) | [![Deploy](https://github.com/GamersCommunity-Dev/Platform/actions/workflows/cd.yml/badge.svg)](https://github.com/GamersCommunity-Dev/Platform/actions/workflows/cd.yml) | [![staging](https://img.shields.io/github/v/tag/GamersCommunity-Dev/Platform?filter=staging%2F*&label=staging)](https://github.com/GamersCommunity-Dev/Platform/tags) |
| [**Gateway**](https://github.com/GamersCommunity-Dev/Gateway) | API entry point in front of the services | [![CI](https://github.com/GamersCommunity-Dev/Gateway/actions/workflows/ci.yml/badge.svg?branch=main)](https://github.com/GamersCommunity-Dev/Gateway/actions/workflows/ci.yml) | – | [![Deploy](https://github.com/GamersCommunity-Dev/Gateway/actions/workflows/cd.yml/badge.svg)](https://github.com/GamersCommunity-Dev/Gateway/actions/workflows/cd.yml) | [![staging](https://img.shields.io/github/v/tag/GamersCommunity-Dev/Gateway?filter=staging%2F*&label=staging)](https://github.com/GamersCommunity-Dev/Gateway/tags) |
| [**Games.WorldOfWarcraft**](https://github.com/GamersCommunity-Dev/Games.WorldOfWarcraft) | World of Warcraft module | [![CI](https://github.com/GamersCommunity-Dev/Games.WorldOfWarcraft/actions/workflows/ci.yml/badge.svg?branch=main)](https://github.com/GamersCommunity-Dev/Games.WorldOfWarcraft/actions/workflows/ci.yml) | [![Integration](https://github.com/GamersCommunity-Dev/Games.WorldOfWarcraft/actions/workflows/integration.yml/badge.svg?branch=main)](https://github.com/GamersCommunity-Dev/Games.WorldOfWarcraft/actions/workflows/integration.yml) | [![Deploy](https://github.com/GamersCommunity-Dev/Games.WorldOfWarcraft/actions/workflows/cd.yml/badge.svg)](https://github.com/GamersCommunity-Dev/Games.WorldOfWarcraft/actions/workflows/cd.yml) | [![staging](https://img.shields.io/github/v/tag/GamersCommunity-Dev/Games.WorldOfWarcraft?filter=staging%2F*&label=staging)](https://github.com/GamersCommunity-Dev/Games.WorldOfWarcraft/tags) |
| [**Games.LeagueOfLegends**](https://github.com/GamersCommunity-Dev/Games.LeagueOfLegends) | League of Legends module | [![CI](https://github.com/GamersCommunity-Dev/Games.LeagueOfLegends/actions/workflows/ci.yml/badge.svg?branch=main)](https://github.com/GamersCommunity-Dev/Games.LeagueOfLegends/actions/workflows/ci.yml) | [![Integration](https://github.com/GamersCommunity-Dev/Games.LeagueOfLegends/actions/workflows/integration.yml/badge.svg?branch=main)](https://github.com/GamersCommunity-Dev/Games.LeagueOfLegends/actions/workflows/integration.yml) | [![Deploy](https://github.com/GamersCommunity-Dev/Games.LeagueOfLegends/actions/workflows/cd.yml/badge.svg)](https://github.com/GamersCommunity-Dev/Games.LeagueOfLegends/actions/workflows/cd.yml) | [![staging](https://img.shields.io/github/v/tag/GamersCommunity-Dev/Games.LeagueOfLegends?filter=staging%2F*&label=staging)](https://github.com/GamersCommunity-Dev/Games.LeagueOfLegends/tags) |
| [**Games.Template**](https://github.com/GamersCommunity-Dev/Games.Template) | Starting point for a new game | [![CI](https://github.com/GamersCommunity-Dev/Games.Template/actions/workflows/ci.yml/badge.svg?branch=main)](https://github.com/GamersCommunity-Dev/Games.Template/actions/workflows/ci.yml) | [![Integration](https://github.com/GamersCommunity-Dev/Games.Template/actions/workflows/integration.yml/badge.svg?branch=main)](https://github.com/GamersCommunity-Dev/Games.Template/actions/workflows/integration.yml) | – | – |

## Shared tooling

| Repository | Role | CI | Other pipelines | Latest tag |
|---|---|---|---|---|
| [**Core**](https://github.com/GamersCommunity-Dev/Core) | .NET building blocks for the services | [![CI](https://github.com/GamersCommunity-Dev/Core/actions/workflows/ci.yml/badge.svg?branch=main)](https://github.com/GamersCommunity-Dev/Core/actions/workflows/ci.yml) | [![Release](https://github.com/GamersCommunity-Dev/Core/actions/workflows/release.yml/badge.svg?branch=main)](https://github.com/GamersCommunity-Dev/Core/actions/workflows/release.yml) | [![version](https://img.shields.io/github/v/tag/GamersCommunity-Dev/Core?filter=v*&label=version)](https://github.com/GamersCommunity-Dev/Core/tags) |
| [**DevKit**](https://github.com/GamersCommunity-Dev/DevKit) | npm packages, dev gateway and game scaffold ([component gallery](https://gamerscommunity-dev.github.io/DevKit/)) | [![CI](https://github.com/GamersCommunity-Dev/DevKit/actions/workflows/ci.yml/badge.svg?branch=main)](https://github.com/GamersCommunity-Dev/DevKit/actions/workflows/ci.yml) | [![Docs](https://github.com/GamersCommunity-Dev/DevKit/actions/workflows/docs.yml/badge.svg?branch=main)](https://github.com/GamersCommunity-Dev/DevKit/actions/workflows/docs.yml) [![Test quality](https://github.com/GamersCommunity-Dev/DevKit/actions/workflows/test-quality.yml/badge.svg?branch=main)](https://github.com/GamersCommunity-Dev/DevKit/actions/workflows/test-quality.yml) | [![version](https://img.shields.io/github/v/tag/GamersCommunity-Dev/DevKit?filter=v*&label=version)](https://github.com/GamersCommunity-Dev/DevKit/tags) |
| [**AgentKit**](https://github.com/GamersCommunity-Dev/AgentKit) | Engineering standards and agent guidelines | [![CI](https://github.com/GamersCommunity-Dev/AgentKit/actions/workflows/ci.yml/badge.svg?branch=main)](https://github.com/GamersCommunity-Dev/AgentKit/actions/workflows/ci.yml) | [![Release](https://github.com/GamersCommunity-Dev/AgentKit/actions/workflows/release.yml/badge.svg?branch=main)](https://github.com/GamersCommunity-Dev/AgentKit/actions/workflows/release.yml) | [![version](https://img.shields.io/github/v/tag/GamersCommunity-Dev/AgentKit?filter=v*&label=version)](https://github.com/GamersCommunity-Dev/AgentKit/tags) |
| [**Local**](https://github.com/GamersCommunity-Dev/Local) | Local stack, observability and server deployment files | – | – | – |

## How it fits together

```mermaid
flowchart LR
  Shell["Platform front (Angular shell)"] --> Gateway
  GameFront["Game fronts (micro-frontends)"] -->|loaded by| Shell
  Gateway <-->|RabbitMQ| PlatformSvc["Platform service (.NET)"]
  Gateway <-->|RabbitMQ| GameSvc["Game services (.NET)"]
```

To add a game, start from [Games.Template](https://github.com/GamersCommunity-Dev/Games.Template) with the [DevKit](https://github.com/GamersCommunity-Dev/DevKit) scaffold.
