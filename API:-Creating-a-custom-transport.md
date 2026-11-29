# Creating a custom transport

ONI Together keeps packet serialization, framing, chunking, batching and dispatch. A custom transport only moves raw bytes between peers and reports stable player IDs.

This page covers the provider contract, server/client implementations, settings, lobby discovery, login, persistence and optional save-transfer support.

Namespaces:

- `ONI_Together_API.Transport`

Reference implementations:

- `ONI-Together-Example-Transports` → `ExampleDirectTransport`
- `ONI-Together-TCP-Transport`
- `ONI-Together-Riptide-Transport`
- `ONI-Together-EOS-Transport`

## What the transport owns

| ONI Together owns | The transport owns |
| --- | --- |
| Packet serialization and dispatch | Opening and closing connections |
| Framing, chunking and batching | Sending and receiving raw byte arrays |
| Packet queue and send modes | Mapping send modes to the backend |
| Save transfer UI and fallback | Optional direct TCP save endpoint |
| Lobby browser UI | Discovery backend and lobby metadata |
| Login UI | Login flow and credentials |
| Player list and session state | Stable peer IDs |

## 1. Project setup

Reference `ONI_Together_API.dll` and the game assemblies used by your transport.

Typical references:

```text
ONI_Together_API.dll
Assembly-CSharp_public.dll
0Harmony.dll
UnityEngine.dll
UnityEngine.CoreModule.dll
```

Do not reference `ONI_Together.dll` directly. Use the API assembly instead.

Your mod needs a standard `mod.yaml` and `mod_info.yaml`. If you bundle native libraries, keep them out of the mod root. ONI's mod loader treats root-level `*.dll` files as managed mod assemblies.

## 2. Provider

Create a provider derived from `TransportProviderBase`:

```csharp
using ONI_Together_API.Transport;
using System.Collections.Generic;

public sealed class MyTransportProvider : TransportProviderBase
{
    public override string Id => "my-transport";
    public override string DisplayName => "My Transport";

    public override TransportCapabilities Capabilities =>
        TransportCapabilities.DirectConnect;

    public override TransportSetting[] GetSettings()
    {
        return new[]
        {
            new TransportSetting
            {
                Key = "address",
                Label = "Address",
                Tooltip = "Address of the host.",
                Placeholder = "127.0.0.1",
                Kind = TransportSettingKind.Text,
                Scope = TransportSettingScope.Client,
                DefaultValue = "127.0.0.1",
                Required = true
            },
            new TransportSetting
            {
                Key = "port",
                Label = "Port",
                Tooltip = "Port used by the transport.",
                Placeholder = "8080",
                Kind = TransportSettingKind.Integer,
                Scope = TransportSettingScope.Both,
                DefaultValue = "8080",
                Required = true
            }
        };
    }

    public override ITransportServer CreateServer() => new MyServer();
    public override ITransportClient CreateClient() => new MyClient();
}
```

All members that ONI Together needs to discover must be **public**.

`ApiVersion` defaults to `TransportAPI.CurrentApiVersion`, currently `1`.

`CreateServer()` and `CreateClient()` must both return non-null objects. The unused side can be a lightweight stub.

## 3. Register the mod

Register once, after all mods have loaded:

```csharp
using HarmonyLib;
using KMod;
using ONI_Together_API.Transport;
using System.Collections.Generic;
using UnityEngine;

public sealed class MyTransportMod : UserMod2
{
    public override void OnAllModsLoaded(Harmony harmony, IReadOnlyList<Mod> mods)
    {
        base.OnAllModsLoaded(harmony, mods);

        if (TransportAPI.RegisterTransport(new MyTransportProvider()))
            Debug.Log("[MyTransport] Registered.");
        else
            Debug.LogWarning("[MyTransport] ONI Together is missing or disabled.");
    }
}
```

Registration is tracked by provider `Id`, so use a stable, unique value.

## 4. Server

```csharp
using ONI_Together_API.Transport;
using System.Collections.Concurrent;
using System.Collections.Generic;

public sealed class MyServer : TransportServerBase
{
    private readonly ConcurrentQueue<(ulong senderId, byte[] payload)> _received = new();

    public override ulong LocalPlayerId => 1; // stable, non-zero host id

    public override string LastError => string.Empty;

    public override void Start(Dictionary<string, string> settings)
    {
        // Read settings, open the listener and add the host to the peer list.
    }

    public override void Update()
    {
        // Poll the native transport and enqueue received payloads.
    }

    public override bool TryDequeueReceived(out ulong senderId, out byte[] payload)
    {
        if (_received.TryDequeue(out var item))
        {
            senderId = item.senderId;
            payload = item.payload;
            return true;
        }

        senderId = 0;
        payload = System.Array.Empty<byte>();
        return false;
    }

    public override ulong[] GetConnectedPlayerIds()
    {
        // Must include the host and every connected peer.
        return new[] { LocalPlayerId };
    }

    public override bool Send(ulong playerId, byte[] payload, int sendMode)
    {
        // Payload is already framed. Send it as-is.
        return false;
    }

    public override void Stop()
    {
        // Close the listener and all peers.
    }
}
```

### Server rules

- `Update()` and `TryDequeueReceived()` run on the Unity main thread.
- Queue packets from background socket threads and drain them only in `TryDequeueReceived()`.
- `GetConnectedPlayerIds()` must include the host and every peer that can send packets.
- Add peers as soon as they connect, not after the first game packet. This lets the handshake mark them protocol-verified.
- Player IDs must be stable, non-zero, and match on both sides.
- `Send()` receives an already-framed payload. Do not add another header.
- `Stop()` must release sockets, threads, callbacks and native handles.

## 5. Client

```csharp
using ONI_Together_API.Transport;
using System.Collections.Concurrent;
using System.Collections.Generic;

public sealed class MyClient : TransportClientBase
{
    private readonly ConcurrentQueue<byte[]> _received = new();

    public override ulong LocalPlayerId { get; private set; }
    public override ulong HostPlayerId { get; private set; }
    public override bool IsConnected { get; private set; }

    public override void Connect(Dictionary<string, string> settings)
    {
        // Read address/port and open the connection.
    }

    public override void Disconnect()
    {
        // Close the connection.
    }

    public override void Update()
    {
        // Poll the native transport and enqueue received payloads.
    }

    public override bool TryDequeueReceived(out ulong senderId, out byte[] payload)
    {
        if (_received.TryDequeue(out payload))
        {
            senderId = HostPlayerId;
            return true;
        }

        senderId = 0;
        payload = System.Array.Empty<byte>();
        return false;
    }

    public override bool Send(ulong playerId, byte[] payload, int sendMode)
    {
        // Payload is already framed. Send it as-is.
        return false;
    }

    public override string LastDisconnectReason => string.Empty;
    public override string LastDisconnectMessage => string.Empty;
}
```

`Reconnect(settings)` defaults to `Disconnect()` followed by `Connect(settings)`. Override it if the backend supports reconnecting without reopening everything.

Quality indicators are optional:

```csharp
public override int GetPing() => -1;
public override int GetJitterState() => 0;
public override int GetLatencyState() => 0;
public override int GetPacketLossState() => 0;
public override int GetServerPerformanceState() => 0;
```

Return `-1` for unknown ping. Return `0` for an unknown quality state.

## 6. Settings

`GetSettings()` drives the Custom Transport host/join tabs.

| Field | Purpose |
| --- | --- |
| `Key` | Stable setting name passed to `Start` / `Connect` |
| `Label` | UI label |
| `Tooltip` | Hover text |
| `Placeholder` | Input placeholder |
| `Kind` | `Text`, `Integer`, `Boolean`, `Password` |
| `Scope` | `Host`, `Client`, or `Both` |
| `DefaultValue` | Value used when no saved value exists |
| `Required` | Blocks host/join when empty |

Values are always passed as strings:

| Kind | Passed value |
| --- | --- |
| `Text` | Raw text |
| `Integer` | Decimal string |
| `Boolean` | `"1"` or `"0"` |
| `Password` | Raw text |

Address and port are not assumed. If you use the keys `address` and `port`, the UI places them on one row.

### Standard settings keys

`Start` and `Connect` also receive:

| Key | When | Meaning |
| --- | --- | --- |
| `transportId` | Always | Provider ID |
| `displayName` | Always | Player display name |
| `isHost` | Always | `"1"` for host |
| `maxPlayers` | Host only | Configured lobby size |

### Setting persistence

A transport can own its settings instead of relying on the main config cache:

```csharp
private static readonly TransportSettingsStore Store =
    new TransportSettingsStore("my-transport");

private static readonly string[] PersistedKeys =
{
    "address",
    "port"
};

public override bool PersistsSettings => true;

public override bool HasPersistedSettings(TransportSettingScope scope) =>
    Store.HasValues(scope);

public override void OnSettingsChanged(
    TransportSettingScope scope,
    Dictionary<string, string> settings)
{
    Store.Remember(scope, settings, PersistedKeys);
}
```

Use `GetSettings(scope)` to provide role-aware defaults:

```csharp
public override TransportSetting[] GetSettings(TransportSettingScope scope)
{
    return new[]
    {
        new TransportSetting
        {
            Key = "port",
            Label = "Port",
            Kind = TransportSettingKind.Integer,
            Scope = TransportSettingScope.Both,
            DefaultValue = Store.Get(scope, "port", "8080"),
            Required = true
        }
    };
}
```

`TransportSettingsStore` writes:

```text
<persistentDataPath>/ONI_Together/Transports/<provider-id>.json
```

with separate `host` and `client` sections.

## 7. Player IDs

ONI Together uses `ulong` IDs for players.

| Rule | Reason |
| --- | --- |
| IDs must be non-zero | `0` is treated as invalid |
| IDs must be stable | Reconnect and player lists rely on them |
| Host ID must differ from client IDs | Avoid routing loops |
| `GetConnectedPlayerIds()` must include the host | ONI Together validates the full peer list |
| Add peers on connect | Lets the handshake mark them protocol-verified |

Avoid `ulong.MaxValue`; it is used internally as a broadcast target.

## 8. Sending and receiving

`Send()` receives the complete framed payload. The transport must not add packet IDs, lengths or other headers.

Send modes are flags:

| Flag | Value | Meaning |
| --- | ---: | --- |
| `Unreliable` | 0 | Delivery and ordering are not guaranteed |
| `Immediate` | 1 | Flush instead of buffering |
| `NoDelay` | 4 | Drop rather than delay |
| `Reliable` | 8 | Retransmit and preserve ordering |
| `Priority` | 16 | Control lane, separate from world traffic |

Common combinations:

| Combination | Value | Typical use |
| --- | ---: | --- |
| `Unreliable` | 0 | Frequent state updates |
| `Unreliable \| Immediate` | 1 | Position snapshots |
| `Unreliable \| NoDelay \| Immediate` | 5 | Voice or real-time data |
| `Reliable` | 8 | Critical game events |
| `Reliable \| Immediate` | 9 | Handshake and control packets |
| `Reliable \| Priority` | 24 | Hard sync, pause, clock |

The transport decides how to map these flags. Reliable ordered traffic should not share a stream with latency-sensitive position sync.

Example EOS mapping:

| ONI mode | Backend mode | Channel |
| --- | --- | ---: |
| Reliable | Reliable ordered | 0 |
| Unreliable + Immediate | Reliable unordered | 1 |
| Unreliable | Unreliable unordered | 2 |
| Priority | Backend-specific | 3 |

## 9. Optional lobby browser

Override these provider members:

```csharp
public override bool SupportsLobbyBrowser => true;
public override bool SupportsLobbyVisibility => true;

public override void RefreshLobbyList()
{
    // Start an asynchronous search.
}

public override TransportLobbyInfo[] GetLobbyList()
{
    return _browser.Get();
}
```

`TransportLobbyInfo` fields:

| Field | Purpose |
| --- | --- |
| `TransportId` | Provider ID |
| `LobbyId` | Backend lobby identifier |
| `Name` | Lobby name |
| `HostName` | Host display name |
| `ColonyName` | Colony metadata |
| `PlayerCount` / `MaxPlayers` | Population |
| `PingMs` | `-1` when unknown |
| `Cycle` | Current cycle |
| `DuplicantAlive` / `DuplicantTotal` | Duplicant metadata |
| `HasPassword` | Password indicator |
| `Visibility` | Public / Friends Only / Private |
| `JoinSettings` | Values passed into the client `Connect()` |

Browser joins pass `JoinSettings` directly into `Connect()`. Save any backend-specific IDs there.

## 10. Optional lobby metadata and visibility

`SetLobbyAdvertisement` is called with the host's current lobby data:

```csharp
public override void SetLobbyAdvertisement(TransportLobbyAdvertisement advertisement)
{
    _server?.UpdateAdvertisement(advertisement);
}
```

`TransportLobbyAdvertisement` contains:

- `Name`
- `HostName`
- `Visibility`
- `HasPassword` / `PasswordHash`
- `MaxPlayers`
- `Data` — colony name, cycle, duplicant counts and custom metadata

`SetLobbyVisibility` is called when the host changes Public / Friends Only / Private.

## 11. Optional login

Providers that need an account can expose a login state:

```csharp
public override bool RequiresLogin => true;

public override TransportLoginState LoginState => _state;
public override string LoginMessage => _message;

public override void BeginLogin()
{
    // Start or retry login.
}

public override void EndLogin()
{
    // Log out and clear saved credentials.
}
```

| State | Meaning |
| --- | --- |
| `NotStarted` | Waiting for the player to press Login |
| `LoggingIn` | Login flow running |
| `Ready` | Host/Join enabled |
| `Failed` | Login failed; show `LoginMessage` |
| `LoggingOut` | Logout in progress |

ONI Together shows the Login button and disables host/join until the state is `Ready`.

## 12. Optional direct TCP save transfer

Advertise the capability:

```csharp
public override TransportCapabilities Capabilities =>
    TransportCapabilities.DirectConnect |
    TransportCapabilities.TcpFileTransfer;
```

Server:

```csharp
public override int GetFileTransferPort()
{
    return _useDirectTcp ? _configuredPort + 1 : 0;
}
```

Client:

```csharp
public override string GetFileTransferHost()
{
    return _configuredAddress;
}
```

Return `0` or an empty string to use the normal chunked packet path.

ONI Together owns the TCP listener, token, framing, progress UI and fallback. The transport only says where the endpoint is.

Do not advertise `TcpFileTransfer` for relay-only transports.

## 13. Common mistakes

| Mistake | Result |
| --- | --- |
| Adding a header in `Send()` | ONI Together cannot decode packets |
| Blocking in `Update()` | Game stutters |
| Draining sockets directly in `TryDequeueReceived()` | Threading bugs |
| Changing player IDs after connect | Handshake and routing break |
| Forgetting the host in `GetConnectedPlayerIds()` | Host is treated as missing |
| Adding peers only after the first packet | Protocol verification stalls |
| Returning `null` from `CreateServer()` or `CreateClient()` | Provider is rejected |
| Hardcoding send-mode integers | Breaks when flags change |
| Keeping native callbacks after `Stop()` | Use-after-free crashes |
| Bundling native DLLs in the mod root | ONI's mod loader tries to load them as managed assemblies |

## 14. Testing checklist

- Host and join with two game instances.
- Restart both sides and confirm settings persist.
- Switch providers and confirm the selected provider is remembered.
- Send a large payload to verify chunking.
- Verify reliable ordered traffic and position sync separately.
- Test packet loss and reconnect.
- Test the lobby browser, lobby codes and visibility if supported.
- Verify the host is included in the player list.
- Confirm `Stop()` leaves no threads or native callbacks behind.
- Test the direct TCP save path and the packet fallback.
- Check `Player.log` for transport warnings during connect and disconnect.

## 15. Minimal transport checklist

- [ ] Provider derives from `TransportProviderBase`
- [ ] Provider has a stable unique `Id`
- [ ] `CreateServer()` and `CreateClient()` return non-null
- [ ] Server and client player IDs are stable and non-zero
- [ ] `GetConnectedPlayerIds()` includes the host
- [ ] `Send()` passes the payload unchanged
- [ ] `Update()` never blocks
- [ ] `TryDequeueReceived()` only drains a main-thread queue
- [ ] Settings use string values and standard keys
- [ ] `Stop()` releases all resources
- [ ] Provider is registered from `OnAllModsLoaded`