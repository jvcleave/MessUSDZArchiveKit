# MessUSDZArchiveKit Consumers

Verified against the local Codex project checkouts on November 29, 2026. Use this
inventory to identify affected projects when changing the writer or releasing a
new package version. Paths are relative to the named repository.

## Direct Consumers

| Codex project | Use | Dependency and call sites |
| --- | --- | --- |
| EARTH KIT (`MessEarthKit`) | Writes Earth USDZ exports and packages static GLB-to-USDZ conversions. | `Package.swift`, `Sources/MessEarthKit/API/EarthUSDZExporter.swift`, and `Sources/MessEarthKit/API/EarthStaticGLBUSDZConverter.swift` |
| `MessCharacterCreator` (private checkout) | Packages character USDZ exports through `MessCharacterCreatorKit`. | `Package.swift` and `Sources/MessCharacterCreatorKit/Export/CharacterUSDZArchive.swift` |

Both manifests require exactly `0.1.0`. Their `Package.resolved` files pin
revision `e2a77017046da1beeb04722c981133af033e399f`.

## Downstream Apps

Both app projects link `MessSceneEditor`, which calls EarthKit's static
GLB-to-USDZ converter for Earth capture imports. `MessSceneEditor` declares the
EarthKit dependency in `Packages/MessSceneKit/Package.swift` in the
MessSceneApp repository.

| Codex project | Target and dependency path | Xcode project |
| --- | --- | --- |
| `MessSceneApp` | Editor app → `MessSceneEditor` → `MessEarthKit` → `MessUSDZArchiveKit` | `MessSceneApp.xcodeproj/project.pbxproj` |
| `MessApp` | App → `MessSceneEditor` → `MessEarthKit` → `MessUSDZArchiveKit` | `MessApp.xcodeproj/project.pbxproj` |

## MESS Workspace

The `MESS` Codex project is the umbrella workspace. Its shared
`MESS.xcworkspace/xcshareddata/swiftpm/Package.resolved` records the same
`0.1.0` pin. Check the direct manifests, the downstream target dependencies,
and this workspace lockfile when refreshing the inventory.
