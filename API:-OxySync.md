# OxyRecon

**OxyRecon** is the reconciliation engine inside ONI Together. While OxySync keeps the live simulation in sync as things happen, OxyRecon is the periodic safety net that compares what the host and each client think exists in the world and repairs the differences.

It lives under `ONI_Together/Networking/OxySync/OxyRecon/` and is **internal to the mod** — it is not part of `ONI_Together_API`, and third-party mods cannot reference it. It is also transport-agnostic: the engine works on hashes, records and byte arrays, and the owning OxySync behaviour moves those blobs over the network.

## What it is for

Live sync is fast, but packets can be dropped, a client can miss a spawn or removal during a hitch, or a late joiner can start from an incomplete snapshot. OxyRecon's job is to notice that a region of the world no longer matches the host and send only the missing or changed pieces.

The key idea is **presence hashing**:

- Every reconcilable thing is turned into a small **record** (a world tile cell, a critter, a building, a plant, a loose item).
- Each record has a stable **key** and a **64-bit hash** of its presence-relevant state (what it is and where it is — not continuously changing values like an entity's exact position or a dupe's needs).
- Records are grouped into **chunks** of 16×16 cells, chunks into **regions** of 2×2 chunks, and regions into **worlds**.
- Hashes are combined into one hash per chunk, one per region, and one per world. If a world's hash matches, nothing below it needs checking.

Because hashing is hierarchical, a client that is already correct costs almost nothing: the host sends one small world manifest, the hashes match, and reconciliation stops there.

## How it works

### 1. Host publishes a world manifest

Each domain on the host keeps an index of its records by world, region and chunk. On a timer (and when something changes), it builds a **world manifest**: a list of `(worldId, worldHash)`. For each syncer this travels to clients as a `[SyncVar]` byte-array blob on the OxySync `NetworkBehaviour`.

### 2. Client compares its own presence

When a client receives a world manifest, it scans its local world to build its own presence index and compares world hashes. Any world whose hash differs is a mismatch. (A world the client has but the host doesn't, or vice versa, also counts as a mismatch.)

### 3. Region manifest

The client asks the host for the region manifest of each mismatched world (`[Command]`). The host replies to that client (`[TargetRpc]`) with `(regionX, regionY, regionHash)` entries, split into multiple blobs if needed. The client compares each region and keeps the mismatched region keys.

### 4. Chunk manifest

For each mismatched region, the client asks for the chunk manifest. The host returns `(localChunkIndex, chunkHash)` for the four chunks in that region. The client compares them and collects the **mismatched chunks**.

Crucially, this comparison happens in both directions: a chunk is flagged if the client's hash differs from the host's, and also if the host has a non-zero hash for a chunk the client doesn't have at all. Missing chunks are discovered, not just differing ones.

### 5. Chunk snapshot

The client requests snapshots for the mismatched chunks. For each one, the host gathers all records in that chunk, sorts them by key hash for determinism, and encodes them with the domain's snapshot codec. Large chunks are split into multiple parts.

Every part is sent with:

- the chunk key,
- a **snapshot id** (so parts of one snapshot are grouped together),
- the host **revision**,
- an `isLast` flag,
- the encoded records.

The client assembles the parts in an accumulator. When the last part arrives it checks the revision, compares the snapshot's chunk hash against its local chunk hash, and only then applies the snapshot. A snapshot that matches local state is skipped, and a snapshot older than the last applied revision is ignored.

After applying, the client rebuilds its local presence for the affected domain so the next comparison reflects the new state.

### 6. Periodic refresh

The host also re-scans its records periodically (each syncer has its own sweep cadence) and republishes manifests, so reconciliation naturally heals drift over time. Most syncers have clients request a fresh world manifest every 30 seconds, and the engine prunes stale partial accumulators after 30 seconds.

## Revisions

The engine tracks a monotonically increasing **revision** for host data and a **manifest revision** for published manifests. Clients track the **applied revision**.

- Host upserts, removes and rebuilds bump the revision.
- Building or updating a manifest bumps the manifest revision.
- A client ignores snapshots whose revision is lower than what it has already applied.
- The host can refresh a known record (for example an entity's live transform) without hashing it as a change or bumping the revision, so a repair snapshot spawns entities at their current position rather than an old sweep-time position.

A snapshot is applied at most once per revision change, and duplicate or out-of-order parts are harmless because accumulators are keyed by snapshot id and chunk.

## Domains

A **reconciliation domain** tells the engine how to describe one kind of world content. Every domain implements `IReconciliationDomain<TKey, TRecord>`:

- which worlds exist (`ReconWorlds.GetKnownWorldIds()`),
- how to capture all host records,
- how to capture the client's local presence as `(key, hash, chunks)`,
- how to derive a key and hash from a record,
- which chunk(s) a record belongs to,
- which chunk codec encodes/decodes a list of records for snapshots,
- whether a chunk is currently hidden from this client,
- how to apply an authoritative snapshot to the local game.

The engine itself is generic and knows nothing about ONI. Each domain is paired with a syncer (`NetworkBehaviour`) that owns an engine, drives the timers and commands, and calls the domain's apply logic.

Built-in domains:

| Domain | Record | Owner syncer | What it reconciles |
|---|---|---|---|
| `WorldTilePresenceDomain` | `WorldTileCellRecord` | `WorldTileLifecycleSyncer` | Natural solid world tiles (element, mass, temperature, disease) |
| `EntityPresenceDomain` | `EntityReconRecord` | `EntityLifecycleSyncer` | Duplicants, critters and eggs (by NetId) |
| `BuildingPresenceDomain` | `BuildingLifecycleRecord` | `BuildingLifecycleSyncer` | Constructed buildings |
| `PlantPresenceDomain` | `PlantSpawnData` | `PlantLifecycleSyncer` | Growing plants and their mutations/analysis |
| `GroundItemPresenceDomain` | `GroundItemReconRecord` | `GroundItemLifecycleSyncer` | Loose pickupable items and debris |

Each domain also owns the specifics of "what counts". For example:

- World tiles only reconcile natural solid cells; building-owned cells are skipped so a tile reconciliation cannot overwrite a building.
- Entities exclude stored items, printing-pod preview dupes and entities owned by another domain (items, plants, buildings).
- Ground items exclude stored/equipped items, critters, eggs and duplicants.
- Plant and ground-item registries rebuild themselves when the game/world changes.

## Fog of war and viewport suppression

Reconciliation should not reveal the map or waste bandwidth on places a client cannot see. The engine asks the domain `IsChunkSuppressedOnClient(chunk)` before putting a chunk in the mismatch list or applying its snapshot.

Built-in domains suppress chunks that are fully fogged. `WorldTilePresenceDomain` additionally suppresses chunks outside the client's current viewport and chunks in inactive worlds (the client only reconciles the active world).

Suppressed chunks are remembered in a `suppressed` set. When fog clears or a chunk becomes visible, `CollectRevealedSuppressedChunks` reports those chunks so the owning syncer can request a fresh comparison for them. Until then, the host's snapshot for that chunk is decoded only to be discarded as "skipped fog".

## Codecs and wire format

The manifest and snapshot blobs are versioned binary formats using `BinaryWriter`/`BinaryReader` with defensive limits from `PresenceCodecFormat`:

- maximum blob size: 1 MB,
- maximum worlds: 1024,
- maximum regions per world: 4096,
- maximum chunks per region: 4.

Decoders validate the version byte, counts, ranges and that the stream is fully consumed, returning `false` (and the engine logging a *Malformed* diagnostic) rather than throwing on bad data.

Manifests are chunked into multiple blobs by size (`MaxManifestBlobBytes`, typically 800 bytes in the syncers), and region manifests carry a `PartIndex`/`TotalParts` header so the client can reassemble arbitrary splits before comparing.

Snapshot blobs are encoded by the domain's snapshot codec (`ICodec<List<TRecord>>`). When checking whether a decoded snapshot differs from local state, the engine recomputes the chunk hash only from records whose chunk keys include the requested chunk, so unrelated records cannot affect the comparison.

## Applying a snapshot

Application is always domain-specific and must be host-authoritative from the client's point of view: the snapshot is the truth, and the client mutates or destroys local objects to match it.

Typical patterns used by the domains:

- **World tiles**: compare present cells against the local grid, apply solid element/mass/temperature/disease via the game's cell messages, remove natural solids that are no longer present, and skip any cell owned by a building. An `IsApplyingReconciliation` flag tells patches not to echo the change back as a network event.
- **Entities**: build a map of authoritative NetIds, keep existing objects with matching NetIds, destroy duplicates and extras, spawn genuinely missing entities, and update position/key if a NetId was remapped.
- **Buildings / plants / ground items**: match by key/NetId, destroy extras, spawn missing objects, and let existing live sync handle state refreshes.

Because applying a snapshot may spawn or destroy objects, syncers guard against re-entrancy and suppress follow-up broadcasts during apply. The apply is wrapped in try/catch by the engine; failures are recorded as diagnostics and rethrown only after being logged.

## Summary

OxyRecon is a hierarchical, hash-based reconciliation loop: the host advertises world hashes, clients drill down only into mismatched regions and chunks, and only mismatched chunks receive authoritative record snapshots. It is revisioned, fog-aware, format-validated and instrumented, and it exists to repair the drift that live sync cannot guarantee away.