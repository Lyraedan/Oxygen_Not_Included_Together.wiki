`SpawnUtilsAPI` (namespace `ONI_Together_API.Misc`) lets the host create entities that are automatically assigned a `NetworkIdentity` and replicated to all clients. `NetworkIdentityRegistryAPI` (namespace `ONI_Together_API.Networking`) resolves those entities later by their network id (`NetId`).

## Spawning networked entities

Only the **host** may spawn. Both overloads return `null` when ONI Together isn't loaded, the local player isn't the host, or the input is invalid.

```csharp
using ONI_Together_API.Misc;
using UnityEngine;

// Spawn a prefab by GameObject.
GameObject spawned = SpawnUtilsAPI.KNetInstantiate(somePrefab, position);

// Spawn an element resource (e.g. ore) preserving mass, temperature and disease.
GameObject ore = SpawnUtilsAPI.KNetInstantiate(
    elementHash: (int)SimHashes.IronOre,
    position:    position,
    mass:        100f,
    temperature: 293.15f,
    diseaseIdx:  0,
    diseaseCount: 0);
```

| Overload | Parameters |
|----------|------------|
| `KNetInstantiate(GameObject prefab, Vector3 position, bool isActive = true)` | Prefab + world position |
| `KNetInstantiate(int elementHash, Vector3 position, float mass, float temperature, byte diseaseIdx, int diseaseCount)` | Element resource with simulation data |

## Looking up networked entities

Every networked entity is registered under an `int` network id (`NetId`) assigned by its `NetworkIdentity`. `NetworkIdentityRegistryAPI` resolves those ids on any peer.

| Method | Returns | Description |
|--------|---------|-------------|
| `TryGet(int netId, out GameObject gameObject)` | `bool` | GameObject for a `NetId` |
| `TryGetComponent<T>(int netId, out T component)` | `bool` | Component of type `T` on that GameObject |

Both return `false` (and a `null`/`default` out value) if the entity isn't found or the mod isn't loaded.

```csharp
using ONI_Together_API.Networking;
using UnityEngine;

if (NetworkIdentityRegistryAPI.TryGet(netId, out GameObject entity))
{
    // use entity
}

if (NetworkIdentityRegistryAPI.TryGetComponent<PrimaryElement>(netId, out var primaryElement))
{
    // use primaryElement
}
```

## Getting a `NetId` on the host

When creating objects yourself, ensure a `NetworkIdentity` exists. The internal helper (wired when the API is bridged) is:

```csharp
using Shared.Helpers;

int netId = NetIdentityHelper.AddOrGetNetId(gameObject);      // assign or fetch
int same  = NetIdentityHelper.OverrideNetId(gameObject, id);  // force a specific id
```

> For most cases prefer `SpawnUtilsAPI.KNetInstantiate`, which handles identity assignment and replication for you.