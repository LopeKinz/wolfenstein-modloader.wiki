# TNC c3v1_custom – Alias Prototype

Generated from the authentic DLC-3 archive without modifying the Steam installation.

- Alias: `game/dlc/c03/c3v1_custom`
- Mapspec: `base/packagemapspec.json` (Chunk 26)
- Inventory: `243` name-based assets, of which `210` are map-critical assets
- Source: `<Steam library>\steamapps\common\Wolfenstein.II.The.New.Colossus\dlc\dlc_2\base\chunk_22.resources` (read-only)

## Conscious Limitation

This is not yet a runnable Custom Map bundle. `chunk_26.resources` and `chunk_26.texdb` are intentionally missing. Furthermore, internal references (Proc, World-Tome, Collision, Navmesh, PVS, Shadow, and Entities) have not been byte-for-byte rewritten to `c3v1_custom`. Therefore, a start test would not constitute a valid map test.

`bundle_status.json` contains the negative controls. Only a complete, renamed Chunk/Texdb set may be copied into an isolated search path.
