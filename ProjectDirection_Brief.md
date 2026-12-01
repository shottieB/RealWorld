\# RealWorld (Living World) — Project Direction \& Technical Brief



\*\*Public Vision Name:\*\* Living World  

\*\*Unreal Project \& Module:\*\* `RealWorld` (`REALWORLD\_API`, Unreal Engine 5.7)  

\*\*Geospatial Foundation:\*\* Cesium for Unreal + OpenStreetMap (Overpass API)  

\*\*Target Hardware:\*\* AMD Ryzen 5 4500 / RX 6600 (8 GB VRAM)  

\*\*Primary Prototype Location:\*\* Cadogan Terrace, London E9 (`Lat: 51.540800`, `Lon: -0.027900`, `Height: 10.0`) \*(supports dynamic loading at any global coordinates)\*



\---



\## 1. Core Vision \& Design Pillars

> \*\*"First, regenerate the world. Then bring it to life."\*\*  

> \*"The world is regenerated from the real world. The life inside it is simulated."\*



\* \*\*Procedural Reconstruction Over Raw Geospatial:\*\* Streamed Cesium meshes provide geographic reference, not the finished playable environment. Unreal Engine reconstructs crisp, interactive custom meshes (terrain, roads, kerbs, pavements, buildings) and runs the simulation.

\* \*\*Autonomous Living World:\*\* NPCs follow independent 24-hour schedules (morning commuters/school runs, daytime shops/deliveries, evening pubs/restaurants, overnight workers), businesses observe opening hours, and weather evolves without player triggers.

\* \*\*Ordinary-Person Agency:\*\* The player is an ordinary resident—not a god-sim controller—who walks, drives, cycles, uses public transport, works, shops, socialises, builds a home, and experiences emergent opportunities with persistent consequences.

\* \*\*Strict Separation of Reality \& Fiction:\*\* Every external data record stores `source\_id`, `data\_type`, `geographic\_position`, `value`, `unit`, `observed\_at`, `received\_at`, `valid\_until`, `quality`, and `status` (`Live`, `Forecast`, `Historical`, `Inferred`, `Game`, `TestOverride`, `Stale`). Fictional NPCs, simulated businesses, and developer overrides must never be presented as real-world facts.

\* \*\*PIE Verification Standard:\*\* A C++ class is not complete until its materials, references, and runtime behaviour are verified in Play In Editor (PIE).



\---



\## 2. Current Technical Baseline (Implemented in C++)

\* \*\*Streaming Grid (`AWorldChunkManager`):\*\* Streams a `3 × 3` grid (`600 m × 600 m` active window) of \*\*`200 m × 200 m` (`20000.0f` cm)\*\* chunks around the player, dynamically resizing `ACesiumCartographicPolygon` to clip local Cesium tiles while preserving distant horizon terrain.

\* \*\*Terrain \& Roadbed Grading (`ATerrainChunkActor`):\*\* Samples Cesium World Terrain (`GridResolution = 21`, `10 m` spacing), caches heights in `Saved/TerrainCache/Chunk\_X\_Y.bin`, locks player movement (`MOVE\_Flying`) until collision is ready, and levels road corridors via `GradeTerrainAlongPolylines()`.

\* \*\*Live OSM Ingestion (`UOverpassDataFetcher`):\*\* Queues single HTTP POST requests (`MaxConcurrentRequests = 1`) using \*\*`https://ovp.dresel.systems/api/interpreter`\*\* (primary) with `overpass-api.de` fallbacks, caching non-empty responses in `Saved/OSMCache/Chunk\_X\_Y.json`.

\* \*\*Roads \& Curved Kerbs (`URoadNetworkGenerator`):\*\* Generates Section 0 (Asphalt) and Section 1 (15 cm chamfered kerbs, 200 cm pavements, and 10-segment circular intersection corner fillets).

\* \*\*Buildings (`UBuildingGenerator`):\*\* Extrudes OSM building footprints with downward skirts into Section 0 (Walls) and Section 1 (Roof).



\---



\## 3. System Architecture \& Engineering Standards

1\. \*\*Four-Layer Decoupling:\*\* Keep `Data Ingestion` (centralised, rate-limited, cached HTTP subsystems—no secrets in packaged client) → `Normalised WorldDataRecord` (WGS84, SI units, provenance tags) → `World \& Game Simulation` → `Presentation/UI` strictly separated.

2\. \*\*Regional Procedural Architecture System ("One Engine, Many Identities"):\*\*

&#x20;  \* Separate three layers: \*\*C++ Generation Engine\*\*, \*\*Data-Driven Regional Profiles\*\* (`Country/Region` → `Regional Tradition` → `City/Town` → `Neighbourhood \& Building Use` → `Individual Building + Bounded Variation`), and \*\*Reusable Modular Asset Kit\*\* (doors, windows, pitched roofs, chimneys, shopfronts).

&#x20;  \* Start with a focused \*\*British\*\* profile that captures local variation between towns, neighbourhoods, and eras (Victorian terraces, post-war estates, high-street shopfronts).

&#x20;  \* Assign every building a stable \*\*Building ID\*\*, category (`house`, `shop`, `cafe`, `pub`, `office`, `school`, `factory`), entrance positions, occupancy, and operating hours so NPC routines and businesses hook directly into generated buildings.

3\. \*\*Live Weather Controller (`Open-Meteo`):\*\*

&#x20;  \* Poll `://open-meteo.com` every \*\*15 minutes\*\* (CC BY 4.0 attribution) using exact current variable names: `temperature\_2m`, `wind\_speed\_10m`, `wind\_direction\_10m`, `cloud\_cover`, `precipitation`, `rain`, `snowfall`, `weather\_code` (WMO 0–99), `visibility`, `is\_day`, `sunrise`, and `sunset`.

&#x20;  \* Keep a strong `UPROPERTY()` reference on async HTTP fetchers, wire rate-limiting (`CanRequest`/`RecordRequest`), align `ValidUntil` (`>= 900s`) with the 15-minute poll interval, pass fresh visibility into weather classification, and broadcast events when `TestOverride` changes.

&#x20;  \* Drive \*\*surface wetness, roughness, traction, fog, sky, clouds, and Niagara rain/snow\*\*—never deform road width or kerb height based on weather.

4\. \*\*Three-Tier NPC Population:\*\*

&#x20;  \* \*\*Background NPCs:\*\* Lightweight pavement/crossing crowd flow with minimal memory.

&#x20;  \* \*\*Local NPCs:\*\* Named residents/workers with occupations, schedules, basic needs, small social circles, and weather reactions.

&#x20;  \* \*\*Important NPCs:\*\* Deep routines, persistent relationship memory, varied dialogue, and local story hooks.

&#x20;  \* Connect schedules directly to real generated Building IDs and entrances using \*\*StateTree\*\*, \*\*AI Controllers + NavMesh\*\*, \*\*EQS\*\*, and \*\*Gameplay Tags\*\*, scaling update frequency by distance and NPC tier.

5\. \*\*Time \& Selective Persistence:\*\*

&#x20;  \* Support real local time alongside an optional scaled or hybrid time setting (explicitly labelled in UI).

&#x20;  \* Gather and restore player state, inventory, owned property, important NPC relationship/schedule shifts, business states, and active scenarios—never bloat save files with transient crowd positions or raw weather responses.



\---



\## 4. Prioritised Development Roadmap

1\. \*\*Stabilise Procedural Streets \& Terrain:\*\* \*(Current)\* Raise `AsphaltZOffsetCm` (`12.0f`) and deepen roadbed grading (`-10.0f`) so dark asphalt carriageways render cleanly above 10 m terrain triangles, tune UV tiling, and add UK road markings + street props (HISM lampposts, trees, bollards).

2\. \*\*Regional London Buildings \& Identities:\*\* Upgrade `UBuildingGenerator` with regional London facades, pitched roofs, windows, and stable Building IDs / entrance metadata.

3\. \*\*Live Weather Prototype (`Open-Meteo`):\*\* Implement validated 15-minute polling, strong-referenced async lifecycle, smooth sky/rain/wetness/fog transitions, and developer override events.

4\. \*\*Character \& Everyday Interaction:\*\* Add `InteractionComponent` (`IInteractable` line trace), usable doors/objects, personal inventory, clothing/comfort state, and a home/sleep loop.

5\. \*\*NPC Prototype (10–20 Scheduled NPCs):\*\* Connect schedules + StateTree + NavMesh so test NPCs travel between real building entrances and react individually to rain/weather.

6\. \*\*First Playable Neighbourhood (Cadogan Terrace, London E9):\*\* Make a small set of buildings enterable (one home, one shop/café, one work/activity loop), add business hours, basic economy, and full state gather/restore `SaveGame` persistence.

7\. \*\*Multi-Region Expansion \& Additional Feeds:\*\* Add new regional profiles, optional live transit/aviation feeds (interpolated entities), and broader world streaming after profiling on target hardware.



\---



\## 5. Source Control \& Security Rules

\* \*\*Two-Repository Separation:\*\* Keep the full Unreal project source in a \*\*private repository\*\* (with Git LFS enabled for `.uasset` and `.umap` files) and reserve the \*\*public repository\*\* strictly for vision docs, progress updates, and media.

\* \*\*Protect Credentials \& Exclude Caches:\*\* Never commit `Content/CesiumSettings/CesiumIonServers/CesiumIonSaaS.uasset` (contains private Cesium Ion tokens) or local cache folders (`Saved/TerrainCache/`, `Saved/OSMCache/`, `Intermediate/`, `Binaries/`).



\---



\## 6. Strict Rules for AI Coding Assistants (8 GB VRAM Guardrails)

1\. \*\*NEVER open `.uasset`, `.umap`, or `.bin` files.\*\* They are binary and will corrupt context.

2\. \*\*NEVER scan the whole directory or read `Plugins/`.\*\* Only read the exact `.h` or `.cpp` file requested.

3\. \*\*Keep edits small and focused.\*\* Modify one function at a time (under 60 lines per edit call) to prevent JSON truncation.

4\. \*\*Preserve working infrastructure.\*\* Keep `REALWORLD\_API`, `ChunkSizeCm = 20000.0f` (200 m), and `https://ovp.dresel.systems/api/interpreter` as primary Overpass endpoint.



