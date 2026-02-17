# Developer Integration API

This page is for plugin developers who want to integrate with DarkTidings.

## Dependency key (manifest)

Use the DarkTidings plugin key in your manifest:

`com.tenebrislux:DarkTidings`

Example:

```json
{
  "Dependencies": {
    "com.tenebrislux:DarkTidings": "*"
  }
}
```

If your integration is optional, place it in `OptionalDependencies` instead.

## Main runtime entrypoints

Use these singletons:

- `Bridge.get()` (recommended primary API root)
- `DRPGManager.get()` (backend/core manager root)

In practice:

- `Bridge.get().players()` for player soul/attribute operations
- `Bridge.get().mobs()` for runtime mob-side integration
- `Bridge.get().stats()` for bridge stat systems
- `Bridge.get().backend()` to access backend definitions/managers

## Recommended usage model

Use `Bridge` as your main integration surface.

Treat `DRPGManager` as backend-definition access when you need direct definition-level reads/writes.

Avoid calling startup lifecycle methods from external plugins:

- `Bridge.start()`
- `Bridge.shutdown()`
- `DRPGManager.setUPCores(...)`
- `DRPGManager.reloadUPCores(...)`

Those are owned by DarkTidings plugin lifecycle.

## Common calls

### Award a specific soul currency

```java
Bridge.get().players().awardPlayerSouls(playerUuid, "darkrpg.souls", 150.0);
```

### Spend soul currency

```java
boolean ok = Bridge.get().players().trySpendSouls(playerUuid, "darkrpg.souls", 75.0);
```

### Set or modify attribute values

```java
Bridge.get().players().setAttributeValue(playerUuid, "darkrpg.health.1", 25.0);
Bridge.get().players().addAttributeValue(playerUuid, "darkrpg.health.1", 1.0);
Bridge.get().players().removeAttributeValue(playerUuid, "darkrpg.health.1", 1.0);
```

### Read soul/attribute definitions from backend

```java
var soulDefs = Bridge.get().backend().souls().getAllDefinitions();
var attrDef = Bridge.get().backend().attributes().getDefinition("darkrpg.health.1");
```

### Apply preset or reload definitions

```java
String presetSummary = Bridge.get().applyPreset("EldenRing");
String reloadSummary = Bridge.get().reloadDefinitionFiles();
```

## Startup timing

Call DarkTidings API after DarkTidings has started.

If you declared it in `Dependencies`, your plugin should load after it.

## Compatibility notes

- Prefer bridge methods first when they exist.
- Keep soul/aspect/attribute keys explicit and valid (for example `darkrpg.souls`, `darkrpg.health.1`).
- If you rely on specific behavior, pin/test against a DarkTidings version.
