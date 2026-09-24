The **ONI Together API** is a NuGet package (`ONI_Together_API`) that lets third-party Oxygen Not Included mods add multiplayer features via **ONI Together**.

Every API call is reflection-based and **null-safe**: it degrades to a no-op (returns `false` / `null` / `0`) when ONI Together is not installed or enabled, so a single mod can support both singleplayer and multiplayer.

## Installation

```
Find on nuget as "ONI_Together_API" or download the API dll from Releases and link it to your mod.
```

## Documentation (Only accurate post 0.8)

| Page | What it covers |
|------|----------------|
| [API: Getting Started](https://github.com/Lyraedan/Oxygen_Not_Included_Together/wiki/API:-Getting-Started) | Set up a mod that uses the API and detect ONI Together |
| [API: Game Events](https://github.com/Lyraedan/Oxygen_Not_Included_Together/wiki/API:-Game-Events) | Subscribe to session, connection and player join/leave events |
| [API: Session Info](https://github.com/Lyraedan/Oxygen_Not_Included_Together/wiki/API:-Session-Info) | Session state, host/client checks, user IDs, player cursor/colour |
| [API: Custom Packets](https://github.com/Lyraedan/Oxygen_Not_Included_Together/wiki/API:-Custom-Packets) | `IPacket`, registration, send modes, `PacketSenderAPI` |
| [API: Spawning and Entities](https://github.com/Lyraedan/Oxygen_Not_Included_Together/wiki/API:-Spawning-and-Entities) | Host-authoritative spawning and `NetId` lookups |
| [API: OxySync](https://github.com/Lyraedan/Oxygen_Not_Included_Together/wiki/API:-OxySync) | High-level `NetworkBehaviour` with `[SyncVar]`, `[Command]`, `[ClientRpc]`, `[TargetRpc]` |

## Mod setup

- [Setting up publiciser requirement on Linux](https://github.com/Lyraedan/Oxygen_Not_Included_Together/wiki/Setting-up-publiciser-requirement-on-Linux) — build-environment setup for the ONI Together mod itself (not required to use the API)

## Links

- [GitHub](https://github.com/Lyraedan/Oxygen_Not_Included_Together)
- [Steam Workshop](https://steamcommunity.com/sharedfiles/filedetails/?id=3630759126)
- [Discord](https://discord.gg/jpxveK6mmY)
- [Trello Board](https://trello.com/b/kq7yVWyU/oxygen-not-included-together)

## License

MIT