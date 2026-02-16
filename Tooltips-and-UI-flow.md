# Tooltips and UI flow

This page explains the current tooltip behavior in Darktidings, because tooltip behavior in modded Hytale can be confusing if you look at it for five minutes and then black out.

## Two tooltip pipelines

### 1) Custom UI tooltip page (`/DRPGTooltip`)

This is the explicit Darktide page with:
- Left panel: selected item details (name, durability, enchant list)
- Right panel: inventory rows you can hover/select

Main classes:
- `DRPGItemTooltipPage`
- `DRPGItemTooltipEventData`
- `DRPGTooltipSelectionEventSystem`

Update sources:
- Slot switching (`SwitchActiveSlotEvent`)
- Inventory transactions (`LivingEntityInventoryChangeEvent`)

This path is great for testing and explicit item inspection.

### 2) Native inventory tooltip (DynamicTooltipsLib)

This is the player-facing "real" hover tooltip in inventory windows.

Main classes:
- `DRPGEnchantmentTooltipProvider`
- `DRPGDynamicTooltipsIntegration`

Provider behavior:
- Reads metadata key: `darkrpg.enchantments`
- Resolves enchant display names from backend definitions
- Adds lines:
  - `Enchantments:`
  - `- <displayName> Lv.<power>`
- Uses deterministic hash input for cache stability

Registration behavior:
- Registered at plugin setup only if `DynamicTooltipsLib` dependency is enabled
- Calls provider refresh for active players

## Metadata schema used

Enchantments are stored under metadata key:
- `darkrpg.enchantments`

Array item format:
```json
{
  "id": "darkrpg.enchantment.VitalityWard",
  "power": 3.0
}
```

## Dependency setup

Manifest key must be:
- `org.herolias:DynamicTooltipsLib`

Not:
- `org.herolias.DynamicTooltipsLib` (this causes codec decode exceptions)

`pom.xml` uses `provided` scope for DynamicTooltipsLib.

## Quick troubleshooting

### Tooltip lines are not showing in native inventory
- Confirm `DynamicTooltipsLib` is loaded by server.
- Confirm manifest optional dependency key uses `group:name`.
- Confirm items actually have `darkrpg.enchantments` metadata.

### `/DRPGTooltip` works but native hover still does not
- Usually means DynamicTooltipsLib is missing, disabled, or mis-identified in manifest.
- The custom page does not require DynamicTooltipsLib.

### Server boot fails with `String does not match <group>:<name>`
- At least one dependency key in manifest is malformed.
- Fix to `group:name` format and restart.
