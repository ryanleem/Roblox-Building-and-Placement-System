# Roblox Building & Placement System

This is a focused Luau building system pulled out of a larger Roblox restaurant game I am working on.

The sample shows the core placement logic without all of the other game systems around it. Players can preview a building piece, rotate it, snap it to other pieces, place it inside their plot, and pick it back up.

## Features

- client-side placement preview
- grid and face-to-face snapping
- horizontal and vertical placement modes
- 30° yaw and pitch rotation
- slanted-piece snapping on top of upright pieces
- overlap checks
- plot boundary checks
- held-item preview
- server-side placement validation
- ownership-aware pickup
- inventory RemoteFunction integration points

## Controls

| Control | Action |
|---|---|
| Left Click | Place selected material |
| Right Click | Rotate yaw by 30° |
| V | Rotate pitch by 30° |
| F | Toggle horizontal / vertical mode |
| Double Right Click | Pick up a placed plank |

## How It Is Split Up

The client handles input and placement previews so building feels responsive.

The server is still responsible for the final placement. It checks things such as whether the player owns the item, owns the plot, is placing inside the plot, and is close enough to the requested position.

That keeps the client from directly creating the final world object.

## Project Structure

```text
src/
├── client/
│   ├── PlacementController.luau
│   ├── PlacementPreview.luau
│   └── HeldItemController.luau
├── server/
│   └── PlacementService.luau
└── shared/
    ├── PlaceableConfig.luau
    └── SnapGeometry.luau
```

## Roblox Studio Setup

This is not a standalone Roblox place file. The scripts are meant to be copied into a Roblox Studio project using the structure below.

```text
ReplicatedStorage
├── PlaceableModels
│   └── Material_WoodenPlank
├── Remotes
│   ├── GetInventorySnapshot
│   ├── PlaceInventoryItem
│   └── PickupPlacedItem
└── BuildingSystem
    ├── PlaceableConfig
    └── SnapGeometry

StarterPlayer
└── StarterPlayerScripts
    └── BuildingSystem
        ├── PlacementController
        ├── PlacementPreview
        └── HeldItemController

ServerScriptService
└── PlacementService
```

`Material_WoodenPlank` can be a Model or BasePart.

Player plots are expected under:

```text
Workspace.PlayerPlots
```

Each plot needs:

- an `OwnerUserId` attribute
- a `PlotOrigin` BasePart

### Inventory Integration

The full restaurant game's inventory system is not included in this repo.

`PlacementService.luau` contains three adapter functions that need to be connected to the inventory system of the Roblox project using this code:

- `selectedInventoryItemId`
- `consumeWoodenPlank`
- `returnWoodenPlank`

More detail is in [`INTEGRATION_NOTES.md`](INTEGRATION_NOTES.md).

## Slanted Placement

Normal center-to-center snapping works for flat or upright pieces, but rotated pieces can leave visible gaps.

The slanted placement logic estimates the lower contact edge of the rotated plank and lines it up with the top of the target piece.

Two values are used to tune that behavior:

```lua
SLANTED_TOP_CATCH_FRACTION = 0.65
SLANTED_CONTACT_INSET = 0.045
```

`SLANTED_TOP_CATCH_FRACTION` controls how much of the top area can trigger the special snap. `SLANTED_CONTACT_INSET` moves the piece slightly into the contact point so small mesh gaps are less noticeable.

## Why This Repo Is Separate

The full game has more materials, inventory logic, doors, persistence, and other systems. I kept this repository smaller so the building code is easier to review on its own.

Material-specific branches for things like window frames, brick walls, and other special cases were left out of this sample.

## Language

- Luau
- Roblox Studio